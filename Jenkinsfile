pipeline {

    agent any

    tools {
        jdk 'jdk21'
        maven 'maven'
    }

    parameters {
        booleanParam(
            name: 'ENABLE_DEPLOYMENT',
            defaultValue: false,
            description: 'Enable Docker push and deployment'
        )
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }

    environment {

        APP_NAME = "book-my-ticket"
        DOCKER_IMAGE = "ranjitavaddebail/book-my-ticket"

        SONAR_SERVER = "SonarQube"
        SONAR_PROJECT_KEY = "book-my-ticket"

        COMPOSE_PROJECT_NAME = "book-my-ticket"
    }

    stages {

        // ========================================
        // 1. VERIFY BUILD ENVIRONMENT
        // ========================================

        stage('Verify Build Environment') {

            steps {

                sh '''
                    set -eu

                    hostname
                    whoami

                    java -version
                    javac -version
                    mvn -version
                    docker --version
                    docker compose version
                    python3 --version
                '''

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {
                    sh 'trivy --version'
                }
            }
        }

        // ========================================
        // 2. CHECKOUT SOURCE CODE
        // ========================================

        stage('Checkout Code') {

            steps {

                checkout scm

                script {
                    env.SONAR_ANALYSIS_OK = 'false'
                    env.SONAR_GATE_READY = 'false'
                }

                dir('sonar-reports') {
                    deleteDir()
                }

                dir('trivy-reports') {
                    deleteDir()
                }

                dir('container-reports') {
                    deleteDir()
                }

                sh '''
                    umask 077

                    mkdir -p sonar-reports
                    mkdir -p trivy-reports
                    mkdir -p container-reports
                '''
            }
        }

        // ========================================
        // 3. BUILD APPLICATION
        // ========================================

        stage('Build JAR') {

            steps {

                echo "Building BookMyTicket application..."

                sh '''
                    mvn -B -ntp clean package -DskipTests
                '''
            }
        }

        // ========================================
        // 4. SONARQUBE ANALYSIS
        // ========================================

        stage('SonarQube Analysis') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    withSonarQubeEnv("${SONAR_SERVER}") {

                        sh '''
                            mvn -B -ntp \
                                org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                                -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                                -Dsonar.projectName="$APP_NAME" \
                                -Dsonar.qualitygate.wait=false
                        '''
                    }

                    script {
                        env.SONAR_ANALYSIS_OK = 'true'
                    }
                }
            }
        }

        // ========================================
        // 5. NON-BLOCKING QUALITY GATE
        // ========================================

        stage('Quality Gate') {

            when {
                expression {
                    env.SONAR_ANALYSIS_OK == 'true'
                }
            }

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    script {

                        def qg

                        try {

                            timeout(time: 10, unit: 'MINUTES') {

                                qg = waitForQualityGate(
                                    abortPipeline: false,
                                    webhookSecretId: 'sonarqube-webhook-secret'
                                )
                            }

                        } catch (
                            org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e
                        ) {

                            if (e.isActualInterruption()) {
                                throw e
                            }

                            error("Quality Gate waiting timed out.")
                        }

                        env.SONAR_GATE_READY = 'true'

                        echo "Quality Gate Status: ${qg.status}"

                        if (qg.status == 'OK') {
                            echo "Quality Gate passed."
                        } else {
                            echo "Quality Gate did not pass."
                            echo "Continuing in report-only mode."
                        }
                    }
                }
            }
        }

        // ========================================
        // 6. GENERATE SONARQUBE JSON REPORTS
        // ========================================

        stage('Generate SonarQube Reports') {

            when {
                expression {
                    env.SONAR_GATE_READY == 'true'
                }
            }

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    withSonarQubeEnv(
                        installationName: "${SONAR_SERVER}",
                        envOnly: true
                    ) {

                        dir('sonar-reports') {

                            sh '''
                                set +x
                                set -eu
                                umask 077

                                fetch_report() {

                                    output="$1"
                                    endpoint="$2"

                                    shift 2

                                    if curl --fail-with-body \
                                        --silent \
                                        --show-error \
                                        --connect-timeout 10 \
                                        --max-time 60 \
                                        -H "Authorization: Bearer $SONAR_AUTH_TOKEN" \
                                        --get "$SONAR_HOST_URL$endpoint" \
                                        "$@" \
                                        -o "$output.tmp"
                                    then
                                        mv "$output.tmp" "$output"
                                    else
                                        echo "Unable to generate $output"

                                        if [ -f "$output.tmp" ]; then
                                            mv "$output.tmp" "$output.error.txt"
                                        fi

                                        return 1
                                    fi
                                }

                                report_failed=0

                                fetch_report \
                                    sonarqube-issues.json \
                                    /api/issues/search \
                                    --data-urlencode "componentKeys=$SONAR_PROJECT_KEY" \
                                    --data-urlencode "ps=500" \
                                    || report_failed=1

                                fetch_report \
                                    sonarqube-metrics.json \
                                    /api/measures/component \
                                    --data-urlencode "component=$SONAR_PROJECT_KEY" \
                                    --data-urlencode "metricKeys=bugs,vulnerabilities,code_smells,coverage,duplicated_lines_density,ncloc,security_hotspots" \
                                    || report_failed=1

                                fetch_report \
                                    sonarqube-quality-gate.json \
                                    /api/qualitygates/project_status \
                                    --data-urlencode "projectKey=$SONAR_PROJECT_KEY" \
                                    || report_failed=1

                                echo "Generating security hotspots report..."

                                fetch_report \
                                    sonarqube-security-hotspots.json \
                                    /api/hotspots/search \
                                    --data-urlencode "project=$SONAR_PROJECT_KEY" \
                                    --data-urlencode "p=1" \
                                    --data-urlencode "ps=100" \
                                    || report_failed=1

                                ls -lh

                                exit "$report_failed"
                            '''
                        }
                    }
                }
            }
        }

        // ========================================
        // 7. DOCKER IMAGE BUILD
        // ========================================

        stage('Docker Build') {

            steps {

                sh '''
                    set -eu

                    docker build \
                        -t "$DOCKER_IMAGE:$BUILD_NUMBER" \
                        -t "$DOCKER_IMAGE:latest" \
                        .
                '''

                script {

                    env.BUILT_IMAGE_ID = sh(
                        script: '''
                            docker image inspect \
                                --format '{{.Id}}' \
                                "$DOCKER_IMAGE:$BUILD_NUMBER"
                        ''',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        // ========================================
        // 8. IMAGE VULNERABILITY SCANNING
        // ========================================

        stage('Trivy Image Vulnerability Scan') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    sh '''
                        set -eu
                        umask 077

                        trivy image \
                            --image-src docker \
                            --scanners vuln \
                            --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL \
                            --timeout 15m \
                            --exit-code 0 \
                            --format json \
                            --output trivy-reports/image-vulnerabilities.json.tmp \
                            "$BUILT_IMAGE_ID"

                        mv trivy-reports/image-vulnerabilities.json.tmp \
                           trivy-reports/image-vulnerabilities.json

                        echo "Image vulnerability scan completed."
                    '''
                }
            }
        }

        // ========================================
        // 9. IMAGE SECRET SCANNING
        // ========================================

        stage('Trivy Image Secret Scan') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    sh '''
                        set +x
                        set -eu
                        umask 077

                        trivy image \
                            --image-src docker \
                            --scanners secret \
                            --timeout 15m \
                            --exit-code 0 \
                            --format json \
                            --output trivy-reports/image-secrets.json.tmp \
                            "$BUILT_IMAGE_ID"

                        # Retain finding metadata, not secret values.

                        python3 - <<'PYTHON'
import json
from pathlib import Path

source = Path("trivy-reports/image-secrets.json.tmp")

try:
    data = json.loads(source.read_text())

    results = []

    for result in data.get("Results") or []:

        findings = []

        for secret in result.get("Secrets") or []:

            findings.append({
                "RuleID": secret.get("RuleID"),
                "Category": secret.get("Category"),
                "Severity": secret.get("Severity"),
                "StartLine": secret.get("StartLine"),
                "EndLine": secret.get("EndLine")
            })

        results.append({
            "Target": result.get("Target"),
            "Secrets": findings
        })

    report = {
        "ArtifactName": data.get("ArtifactName"),
        "Results": results
    }

    Path("trivy-reports/image-secrets.json").write_text(
        json.dumps(report, indent=4)
    )

finally:
    source.unlink(missing_ok=True)
PYTHON

                        echo "Image secret scan completed."
                    '''
                }
            }
        }

        // ========================================
        // 10. DOCKER CONFIGURATION SCANNING
        // ========================================

        stage('Docker Configuration Scan') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    sh '''
                        set -eu
                        umask 077

                        trivy config \
                            --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL \
                            --timeout 10m \
                            --exit-code 0 \
                            --format json \
                            --output trivy-reports/docker-misconfigurations.json.tmp \
                            .

                        mv trivy-reports/docker-misconfigurations.json.tmp \
                           trivy-reports/docker-misconfigurations.json

                        echo "Docker configuration scan completed."
                    '''
                }
            }
        }

        // ========================================
        // 11. OPTIONAL DOCKER LOGIN AND PUSH
        // ========================================

        stage('Docker Login & Push') {

            when {
                expression {
                    params.ENABLE_DEPLOYMENT &&
                    currentBuild.currentResult == 'SUCCESS'
                }
            }

            steps {

                withCredentials([

                    usernamePassword(
                        credentialsId: 'docker-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )

                ]) {

                    sh '''
                        set +x
                        set -eu
                        umask 077

                        export DOCKER_CONFIG="$(mktemp -d)"

                        cleanup() {
                            docker logout >/dev/null 2>&1 || true
                            rm -rf -- "$DOCKER_CONFIG"
                        }

                        trap cleanup EXIT

                        printf '%s' "$DOCKER_PASSWORD" | \
                            docker login \
                                -u "$DOCKER_USERNAME" \
                                --password-stdin

                        docker push "$DOCKER_IMAGE:$BUILD_NUMBER"
                        docker push "$DOCKER_IMAGE:latest"
                    '''
                }
            }
        }

        // ========================================
        // 12. OPTIONAL APPLICATION DEPLOYMENT
        // ========================================

        stage('Deploy Application') {

            when {
                expression {
                    params.ENABLE_DEPLOYMENT &&
                    currentBuild.currentResult == 'SUCCESS'
                }
            }

            steps {

                withCredentials([

                    string(
                        credentialsId: 'cloudinary-url',
                        variable: 'CLOUDINARY_URL'
                    ),

                    usernamePassword(
                        credentialsId: 'mysql-credentials',
                        usernameVariable: 'DB_USERNAME',
                        passwordVariable: 'DB_PASSWORD'
                    ),

                    usernamePassword(
                        credentialsId: 'mail-credentials',
                        usernameVariable: 'MAIL_USERNAME',
                        passwordVariable: 'APP_PASSWORD'
                    ),

                    usernamePassword(
                        credentialsId: 'admin-credentials',
                        usernameVariable: 'ADMIN_EMAIL',
                        passwordVariable: 'ADMIN_PASSWORD'
                    ),

                    string(
                        credentialsId: 'razorpay-key',
                        variable: 'RAZORPAY_KEY'
                    ),

                    string(
                        credentialsId: 'razorpay-secret',
                        variable: 'RAZORPAY_SECRET'
                    )

                ]) {

                    sh '''
                        set +x
                        set -eu

                        case "$CLOUDINARY_URL" in
                            cloudinary://*)
                                echo "Cloudinary configuration is valid."
                                ;;
                            *)
                                echo "Invalid Cloudinary configuration."
                                exit 1
                                ;;
                        esac

                        if ! docker compose config --images | \
                            grep -Fxq "$DOCKER_IMAGE:latest"; then

                            echo "Compose image configuration mismatch."
                            exit 1
                        fi

                        CURRENT_IMAGE_ID="$(docker image inspect \
                            --format '{{.Id}}' \
                            "$DOCKER_IMAGE:latest")"

                        if [ "$CURRENT_IMAGE_ID" != "$BUILT_IMAGE_ID" ]; then
                            echo "Image changed after scanning."
                            exit 1
                        fi

                        docker compose up -d \
                            --no-build \
                            --pull never
                    '''

                    script {
                        env.DEPLOYMENT_COMPLETED = 'true'
                    }
                }
            }
        }

        // ========================================
        // 13. RUNNING CONTAINER VULNERABILITY SCAN
        // ========================================

        stage('Container Vulnerability Scan') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    sh '''
                        set -eu
                        umask 077

                        CONTAINERS="$(docker ps -q \
                            --filter "label=com.docker.compose.project=$COMPOSE_PROJECT_NAME")"

                        if [ -z "$CONTAINERS" ]; then

                            echo "No running application containers found."

                            printf '%s\\n' \
                                '{"status":"SKIPPED","reason":"No running project containers"}' \
                                > container-reports/container-scan-status.json

                            exit 0
                        fi

                        scan_failed=0

                        for CONTAINER_ID in $CONTAINERS; do

                            CONTAINER_NAME="$(docker inspect \
                                --format '{{.Name}}' \
                                "$CONTAINER_ID" | sed 's|^/||')"

                            IMAGE_ID="$(docker inspect \
                                --format '{{.Image}}' \
                                "$CONTAINER_ID")"

                            echo "Scanning container: $CONTAINER_NAME"

                            if trivy image \
                                --image-src docker \
                                --scanners vuln \
                                --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL \
                                --timeout 15m \
                                --exit-code 0 \
                                --format json \
                                --output "container-reports/$CONTAINER_NAME-vulnerabilities.json.tmp" \
                                "$IMAGE_ID"
                            then

                                mv "container-reports/$CONTAINER_NAME-vulnerabilities.json.tmp" \
                                   "container-reports/$CONTAINER_NAME-vulnerabilities.json"

                            else

                                echo "Container image scan failed."
                                scan_failed=1

                            fi

                        done

                        exit "$scan_failed"
                    '''
                }
            }
        }

        // ========================================
        // 14. CONTAINER SECURITY CONFIGURATION
        // ========================================

        stage('Container Security Audit') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    sh '''
                        set -eu
                        umask 077

                        python3 - <<'PYTHON'
import json
import os
import subprocess
from pathlib import Path

project = os.environ["COMPOSE_PROJECT_NAME"]

containers = subprocess.check_output(
    [
        "docker", "ps", "-q",
        "--filter",
        f"label=com.docker.compose.project={project}"
    ],
    text=True
).split()

reports = []
configurations = []
errors = []

for container_id in containers:

    try:
        raw = subprocess.check_output(
            ["docker", "inspect", container_id],
            text=True
        )

        container = json.loads(raw)[0]

    except (subprocess.CalledProcessError, ValueError):
        errors.append({
            "containerId": container_id,
            "error": "Container inspection failed"
        })
        continue

    name = container["Name"].lstrip("/")
    config = container["Config"]
    host = container["HostConfig"]

    issues = []

    def add_issue(issue_id, severity, issue, recommendation):

        issues.append({
            "id": issue_id,
            "severity": severity,
            "issue": issue,
            "recommendation": recommendation
        })

    # 1. Privileged mode

    if host.get("Privileged"):

        add_issue(
            "CTR-001",
            "HIGH",
            "Privileged mode enabled",
            "Disable privileged mode"
        )

    # 2. Root user configuration

    user = config.get("User", "").split(":")[0]

    if user in ("", "0", "root"):

        add_issue(
            "CTR-002",
            "HIGH",
            "Container user defaults to root",
            "Configure a non-root user"
        )

    # 3. Writable root filesystem

    if not host.get("ReadonlyRootfs"):

        add_issue(
            "CTR-003",
            "MEDIUM",
            "Writable root filesystem",
            "Use a read-only root filesystem where possible"
        )

    # 4. Host network

    if host.get("NetworkMode") == "host":

        add_issue(
            "CTR-004",
            "HIGH",
            "Host network mode enabled",
            "Use an isolated container network"
        )

    # 5. Host PID namespace

    if host.get("PidMode") == "host":

        add_issue(
            "CTR-005",
            "HIGH",
            "Host PID namespace shared",
            "Use an isolated PID namespace"
        )

    # 6. Dangerous Linux capabilities

    dangerous_caps = {
        "ALL",
        "SYS_ADMIN",
        "SYS_PTRACE",
        "NET_ADMIN",
        "SYS_MODULE",
        "DAC_READ_SEARCH"
    }

    capabilities = {
        cap.upper().removeprefix("CAP_")
        for cap in (host.get("CapAdd") or [])
    }

    for capability in sorted(capabilities & dangerous_caps):

        add_issue(
            "CTR-006",
            "HIGH",
            f"Sensitive capability enabled: {capability}",
            "Remove unnecessary capabilities"
        )

    # 7. Docker socket exposure

    for mount in container.get("Mounts", []):

        source = mount.get("Source", "")
        destination = mount.get("Destination", "")

        if (
            source.endswith("/docker.sock")
            or destination.endswith("/docker.sock")
        ):

            add_issue(
                "CTR-007",
                "CRITICAL",
                "Docker socket mounted inside container",
                "Remove unnecessary Docker socket access"
            )

    # 8. Missing memory limit

    if host.get("Memory", 0) == 0:

        add_issue(
            "CTR-008",
            "MEDIUM",
            "No memory limit configured",
            "Configure an appropriate memory limit"
        )

    # 9. Disabled security profiles

    security_options = host.get("SecurityOpt") or []

    for option in security_options:

        if option in (
            "seccomp=unconfined",
            "apparmor=unconfined",
            "seccomp:unconfined",
            "apparmor:unconfined"
        ):

            add_issue(
                "CTR-009",
                "HIGH",
                f"Security profile disabled: {option}",
                "Enable appropriate security profiles"
            )

    # 10. Missing no-new-privileges

    if not any(
        option in (
            "no-new-privileges",
            "no-new-privileges:true",
            "no-new-privileges=true"
        )
        for option in security_options
    ):

        add_issue(
            "CTR-010",
            "MEDIUM",
            "No-new-privileges is not explicitly enabled",
            "Enable no-new-privileges where compatible"
        )

    # 11. Host IPC namespace

    if host.get("IpcMode") == "host":

        add_issue(
            "CTR-011",
            "HIGH",
            "Host IPC namespace shared",
            "Use an isolated IPC namespace"
        )

    # 12. Missing CPU limit

    if (
        not host.get("NanoCpus")
        and not host.get("CpuQuota", 0) > 0
        and not host.get("CpusetCpus")
    ):

        add_issue(
            "CTR-012",
            "LOW",
            "No explicit CPU quota or CPU set configured",
            "Configure suitable CPU resource limits"
        )

    configurations.append({
        "container": name,
        "imageId": container["Image"],
        "user": config.get("User"),
        "privileged": host.get("Privileged"),
        "readOnlyRootfs": host.get("ReadonlyRootfs"),
        "networkMode": host.get("NetworkMode"),
        "pidMode": host.get("PidMode"),
        "ipcMode": host.get("IpcMode"),
        "capAdd": host.get("CapAdd"),
        "capDrop": host.get("CapDrop"),
        "memoryLimit": host.get("Memory"),
        "securityOptions": security_options
    })

    reports.append({
        "container": name,
        "containerId": container_id,
        "imageId": container["Image"],
        "totalIssues": len(issues),
        "issues": issues
    })

all_issues = [
    issue
    for report in reports
    for issue in report["issues"]
]

status = (
    "PARTIAL" if errors
    else "COMPLETED" if containers
    else "SKIPPED"
)

summary = {
    "project": project,
    "status": status,
    "containersDiscovered": len(containers),
    "containersScanned": len(reports),
    "totalIssues": len(all_issues),
    "severitySummary": {
        severity: sum(
            issue["severity"] == severity
            for issue in all_issues
        )
        for severity in [
            "CRITICAL",
            "HIGH",
            "MEDIUM",
            "LOW"
        ]
    },
    "containers": reports,
    "errors": errors
}

if not containers:
    summary["reason"] = "No running project containers"

Path("container-reports/container-issues.json").write_text(
    json.dumps(summary, indent=4)
)

Path("container-reports/container-configurations.json").write_text(
    json.dumps(configurations, indent=4)
)

print("Containers scanned:", len(reports))
print("Container security issues:", len(all_issues))

if errors:
    raise SystemExit(1)

PYTHON
                    '''
                }
            }
        }

        // ========================================
        // 15. GENERATE CONSOLIDATED SECURITY REPORT
        // ========================================

        stage('Generate Security Summary') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    sh '''
                        set -eu
                        umask 077

                        python3 - <<'PYTHON'
import json
import os
from pathlib import Path
from collections import Counter

def read_report(path):

    file = Path(path)

    if not file.is_file():
        return None

    return json.loads(file.read_text())

def trivy_summary(path, finding_type):

    data = read_report(path)

    if data is None:

        return {
            "status": "NOT_AVAILABLE",
            "totalIssues": None
        }

    findings = []

    for result in data.get("Results") or []:

        findings.extend(
            result.get(finding_type) or []
        )

    severity = Counter(
        issue.get("Severity", "UNKNOWN")
        for issue in findings
    )

    return {
        "status": "COMPLETED",
        "totalIssues": len(findings),
        "severitySummary": dict(severity)
    }

sonar = read_report(
    "sonar-reports/sonarqube-issues.json"
)

gate = read_report(
    "sonar-reports/sonarqube-quality-gate.json"
)

container_audit = read_report(
    "container-reports/container-issues.json"
)

container_scans = []

for file in sorted(
    Path("container-reports").glob("*-vulnerabilities.json")
):

    container_scans.append({
        "report": file.name,
        **trivy_summary(file, "Vulnerabilities")
    })

summary = {

    "application": os.environ["APP_NAME"],

    "buildNumber": os.environ["BUILD_NUMBER"],

    "imageId": os.environ.get("BUILT_IMAGE_ID"),

    "sonarqube": {

        "status": (
            "COMPLETED" if sonar is not None
            else "NOT_AVAILABLE"
        ),

        "totalIssues": (
            sonar.get("total") if sonar is not None
            else None
        ),

        "qualityGate": (
            gate.get("projectStatus", {}).get("status")
            if gate is not None else "UNKNOWN"
        ),

        "securityHotspotsReportAvailable": Path(
            "sonar-reports/sonarqube-security-hotspots.json"
        ).is_file()
    },

    "imageVulnerabilities": trivy_summary(
        "trivy-reports/image-vulnerabilities.json",
        "Vulnerabilities"
    ),

    "imageSecrets": trivy_summary(
        "trivy-reports/image-secrets.json",
        "Secrets"
    ),

    "dockerMisconfigurations": trivy_summary(
        "trivy-reports/docker-misconfigurations.json",
        "Misconfigurations"
    ),

    "containerVulnerabilities": {
        "reportsGenerated": len(container_scans),
        "reports": container_scans
    },

    "containerSecurityIssues": (
        container_audit if container_audit is not None
        else {
            "status": "NOT_AVAILABLE",
            "totalIssues": None
        }
    )
}

Path("security-summary.json").write_text(
    json.dumps(summary, indent=4)
)

print(json.dumps(summary, indent=4))

PYTHON
                    '''
                }
            }
        }

        // ========================================
        // 16. VERIFY APPLICATION DEPLOYMENT
        // ========================================

        stage('Verify Deployment') {

            when {
                expression {
                    env.DEPLOYMENT_COMPLETED == 'true'
                }
            }

            steps {

                sh '''
                    for attempt in $(seq 1 30); do

                        if curl --fail --silent \
                            --output /dev/null \
                            --max-time 5 \
                            http://localhost:8085/; then

                            echo "Application is responding."
                            exit 0
                        fi

                        echo "Waiting for application startup..."
                        sleep 5

                    done

                    echo "Application verification failed."
                    exit 1
                '''
            }
        }
    }

    // ========================================
    // 17. ARCHIVE ALL JSON SECURITY REPORTS
    // ========================================

    post {

        always {

            archiveArtifacts(
                artifacts: 'sonar-reports/*.json,sonar-reports/*.error.txt,trivy-reports/*.json,container-reports/*.json,security-summary.json',
                allowEmptyArchive: true,
                fingerprint: true
            )

            echo "Pipeline execution completed."
            echo "Check Jenkins artifacts for security reports."
        }

        success {

            echo "Pipeline completed successfully."
            echo "Review security findings in JSON reports."
        }

        unstable {

            echo "Pipeline completed with operational warnings."
            echo "Check scanner errors and available reports."
        }

        failure {

            echo "Pipeline execution failed."
            echo "Review Jenkins console output."
        }

        aborted {

            echo "Pipeline execution aborted."
        }
    }
}
