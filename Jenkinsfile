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

        // Temporary: print Gitleaks error output in the console when a scan fails.
        // Set to "false" once the scan works.
        GITLEAKS_DEBUG = "true"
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
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh 'gitleaks version'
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
                    env.DEPLOYMENT_COMPLETED = 'false'
                    env.HTML_REPORTS_READY = 'false'
                }

                dir('gitleaks-reports') {
                    deleteDir()
                }

                dir('html-reports') {
                    deleteDir()
                }

                sh 'rm -f -- security-summary.json'
                dir('scan-diagnostics') { deleteDir() }
                sh '''
                    set -eu
                    umask 077
                    mkdir -p scan-diagnostics
                    printf '%s' "$BUILD_NUMBER" > scan-diagnostics/build-number
                    cat > scan-diagnostics/runner.py <<'PYDIAG'
import json, os, re, subprocess, sys, tempfile, uuid
from pathlib import Path

def diagnostic(tool, stage, code, text, fallback=None):
    # Publish only controlled descriptions and safe option names, never raw logs.
    patterns = [
        (r'unknown (?:flag|option)|flag provided but not defined|unrecognized (?:argument|option)', 'Unsupported command-line option', 'Check installed CLI help and correct the option.'),
        (r'unknown command', 'Unsupported scanner subcommand', 'Check installed CLI version and help.'),
        (r'\\b401\\b|unauthorized|authentication failed', 'Authentication rejected (possible HTTP 401)', 'Verify the scoped credential and authentication configuration.'),
        (r'\\b403\\b|forbidden|permission denied|access denied', 'Access denied', 'Verify service account permissions and resource access.'),
        (r'not writable|read-only file system', 'Output or report path is not writable', 'Check that the tool can write to the report location.'),
        (r'\\b404\\b|not found|no such image|no such file', 'Requested resource or file not found', 'Verify the image, executable, path or API endpoint.'),
        (r'\\b400\\b|bad request', 'Invalid API request (possible HTTP 400)', 'Verify API parameters against the installed server version.'),
        (r'timed out|timeout|deadline exceeded', 'Operation timed out', 'Check connectivity, load and configured timeout.'),
        (r'no space left', 'Insufficient disk space', 'Check available disk space; request approved cleanup.'),
        (r'certificate|x509|tls handshake', 'TLS or certificate validation failure', 'Verify trusted CA and server certificate; do not disable verification.'),
        (r'could not resolve|no such host|temporary failure in name resolution', 'DNS resolution failure', 'Check DNS and approved network access.'),
        (r'connection refused|no route to host|failed to connect|network is unreachable', 'Network connection failed', 'Check service availability and network routing.'),
        (r'not a git repository|dubious ownership|bad revision', 'Git repository or revision access failure', 'Verify checkout, ownership and fetched references.'),
        (r'database.*(?:download|update)|(?:download|update).*database', 'Scanner database download or update failed', 'Check registry access, network and scanner cache.'),
        (r'compilation failure|compilation error|cannot find symbol', 'Java compilation failed', 'Review compiler diagnostics and source dependencies.'),
        (r'jsondecodeerror|invalid json|invalid findings report', 'Invalid JSON report', 'Verify scanner output and report schema.'),
    ]
    reason, action = fallback or ('Cause not identified from safe diagnostic patterns', 'Authorized operator: inspect restricted console or reproduce with safe diagnostic options.')
    for pattern, message, recommendation in patterns:
        if re.search(pattern, text, re.I):
            reason, action = message, recommendation
            break
    option = re.search(r'(?:unknown flag:|unknown option:|flag provided but not defined:)\\s*(--?[a-zA-Z][a-zA-Z0-9-]{0,60})(?=\\s|$|[=:])', text, re.I)
    if option and reason == 'Unsupported command-line option':
        reason += ': ' + option.group(1)
    record = dict(tool=tool, stage=stage, status='ERROR', exitCode=code, errorMessage=reason, recommendation=action, totalIssues=None, diagnosticType='Sanitized classification; raw output not published')
    root = Path(os.environ['WORKSPACE']) / 'scan-diagnostics'
    root.mkdir(mode=0o700, exist_ok=True)
    (root / (uuid.uuid4().hex + '.json')).write_text(json.dumps(record, indent=2))
    return record

if __name__ == '__main__':
    stage, tool, *args = sys.argv[1:]
    with tempfile.TemporaryFile() as stdout, tempfile.TemporaryFile() as stderr:
        try:
            result = subprocess.run([tool, *args], stdout=stdout, stderr=stderr)
            code = result.returncode
        except OSError as exc:
            diagnostic(tool, stage, 127, str(exc))
            sys.exit(127)
        if code:
            stdout.seek(0); stderr.seek(0)
            text = (stdout.read(2000000)+stderr.read(2000000)).decode(errors='replace')
            record = diagnostic(tool, stage, code, text)
            print(record['errorMessage'], file=sys.stderr)
        # Preserve stdout for command substitutions; do not replay failed output.
        if not code:
            stdout.seek(0)
            import shutil
            shutil.copyfileobj(stdout, sys.stdout.buffer)
        sys.exit(code if code >= 0 else 1)
PYDIAG
                '''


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

                    mkdir -p gitleaks-reports
                    mkdir -p sonar-reports
                    mkdir -p trivy-reports
                    mkdir -p container-reports
                '''
            }
        }

        // ========================================
        // 2b. SECRET SCANNING (GITLEAKS)
        // ========================================
        //
        // Two scans run on every build:
        //   history : every commit reachable from the fetched Git refs
        //   source  : the committed files at HEAD, exported with "git archive"
        //             so build output and report folders are never scanned
        //
        // Secret values are never stored: findings are redacted by Gitleaks and
        // only an allowlist of metadata fields is written to the reports.
        //
        // Script exit codes: 0 = clean, 10 = potential secrets found,
        // 1 = a scan did not complete. Any non-zero result marks the build
        // UNSTABLE, which also blocks Docker push and deployment.
        //
        // To suppress a confirmed false positive, add its fingerprint (shown in
        // the Gitleaks HTML report) to a .gitleaksignore file in the repository,
        // or add an allowlist to .gitleaks.toml.

        stage('Gitleaks Secret Scanning') {

            steps {

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    script {

                        def rc = sh(
                            returnStatus: true,
                            script: '''
                                set +x
                                set -u
                                umask 077
                                python3 - <<'PYTHON'
import json
import os
import re
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

sys.path.insert(0, str(Path(os.environ["WORKSPACE"]) / "scan-diagnostics"))
from runner import diagnostic

OUT = Path("gitleaks-reports")
OUT.mkdir(mode=0o700, exist_ok=True)

# Metadata only. Match, Secret, Author, Email and commit messages are dropped.
KEEP = ("RuleID", "Description", "File", "StartLine", "EndLine", "Commit", "Fingerprint")
SCAN_TIMEOUT = 900
SHALLOW_HELP = (
    "Shallow checkout; history coverage is incomplete. Disable shallow clone in "
    "the job Git settings (Additional Behaviours > Advanced clone behaviours) "
    "and rebuild."
)
DEBUG = os.environ.get("GITLEAKS_DEBUG", "false") == "true"


def show_debug(label, command, result, exc):
    # Console only; never written to the reports. Runs only when a scan fails.
    if not DEBUG:
        return
    stderr = result.stderr if result is not None else getattr(exc, "stderr", None)
    lines = (stderr or b"").decode(errors="replace").splitlines()[-15:]
    print("---- GITLEAKS DEBUG (" + label + ") ----")
    print("command:", " ".join(command))
    print("exit code:", result.returncode if result is not None else "n/a")
    print("stdout bytes:", len(result.stdout) if result is not None else "n/a")
    print("error:", str(exc))
    print("GITLEAKS_* variables set (names only):", sorted(k for k in os.environ if k.startswith("GITLEAKS")))
    for line in lines:
        print("stderr:", re.sub("(?<=://)[^/@ ]+@", "***@", line)[:300])
    print("---- END GITLEAKS DEBUG ----")


def tool_version():
    try:
        done = subprocess.run(
            ["gitleaks", "version"], capture_output=True, text=True, timeout=30
        )
        lines = done.stdout.strip().splitlines()
        return lines[0] if done.returncode == 0 and lines else "unknown"
    except (OSError, subprocess.SubprocessError):
        return "unknown"


def is_shallow():
    done = subprocess.run(
        ["git", "rev-parse", "--is-shallow-repository"],
        capture_output=True, text=True, timeout=60, check=True,
    )
    return done.stdout.strip() == "true"


def export_snapshot(tmp):
    # Export only committed files, so target/, reports and other build output
    # in the workspace cannot cause duplicate or misleading findings.
    archive = Path(tmp) / "source.tar"
    source = Path(tmp) / "src"
    source.mkdir()
    subprocess.run(
        ["git", "archive", "--format=tar", "-o", str(archive), "HEAD"],
        check=True, capture_output=True, timeout=300,
    )
    subprocess.run(
        ["tar", "-xf", str(archive), "-C", str(source)],
        check=True, capture_output=True, timeout=300,
    )
    archive.unlink()
    return source


def scan(mode, label, scope, prepare=None):
    result = None
    with tempfile.TemporaryDirectory(prefix="gitleaks-", dir=WORK) as tmp:
        # The report is read from stdout ("-"), so scanning works even when the
        # scanner cannot see this machine's /tmp or write report files here.
        command = [
            "gitleaks", mode, "--redact=100", "--exit-code", "10",
            "--report-format", "json", "--report-path", "-",
        ]
        if mode == "git":
            command.append("--log-opts=--all")
        command.append(".")
        try:
            cwd = prepare(tmp) if prepare else None
            result = subprocess.run(
                command, cwd=cwd, stdout=subprocess.PIPE,
                stderr=subprocess.PIPE, timeout=SCAN_TIMEOUT,
            )
            if result.returncode not in (0, 10):
                raise ValueError("Scanner execution failed")
            output = result.stdout.decode(errors="replace").strip()
            data = [] if output in ("", "null") else json.loads(output)
            if (
                not isinstance(data, list)
                or not all(isinstance(item, dict) for item in data)
                or (result.returncode == 10 and not data)
            ):
                raise ValueError("Invalid findings report")
            findings = sorted(
                ({key: item.get(key) for key in KEEP} for item in data),
                key=lambda f: (str(f["File"]), f["StartLine"] or 0, str(f["RuleID"])),
            )
            partial = mode == "git" and is_shallow()
            status = "PARTIAL" if partial else ("FINDINGS" if findings else "COMPLETED")
            report = {
                "status": status,
                "scope": scope,
                "scannerVersion": VERSION,
                "totalIssues": len(findings),
                "findings": findings,
            }
            if partial:
                report["reason"] = SHALLOW_HELP
            return report, partial
        except (OSError, ValueError, subprocess.SubprocessError) as exc:
            stderr = result.stderr if result is not None else getattr(exc, "stderr", None)
            text = (stderr or b"").decode(errors="replace") + " " + str(exc)
            report_problem = (
                isinstance(exc, (ValueError, FileNotFoundError))
                and result is not None
                and result.returncode in (0, 10)
            )
            fallback = (
                ("Scanner report missing or invalid", "Verify report creation and JSON schema.")
                if report_problem else None
            )
            code = result.returncode if result is not None else getattr(exc, "returncode", None)
            show_debug(label, command, result, exc)
            record = diagnostic("gitleaks", "Gitleaks " + label, code, text, fallback)
            return {
                **record,
                "scope": scope,
                "scannerVersion": VERSION,
                "findings": [],
                "reason": record["errorMessage"],
            }, True


VERSION = tool_version()
reports = {}
incomplete = False

# Scratch space inside the workspace (not /tmp); removed when the scans end.
WORK = Path(".gitleaks-tmp").resolve()
shutil.rmtree(WORK, ignore_errors=True)
WORK.mkdir(mode=0o700)

try:
    for label, mode, scope, prepare in (
        ("history", "git", "Fetched Git refs", None),
        ("source", "dir", "Committed files at HEAD", export_snapshot),
    ):
        report, partial = scan(mode, label, scope, prepare)
        incomplete = incomplete or partial
        reports[label] = report
        (OUT / ("gitleaks-" + label + ".json")).write_text(json.dumps(report, indent=2))
        print("Gitleaks", label, report["status"], "findings:", report.get("totalIssues"))
finally:
    shutil.rmtree(WORK, ignore_errors=True)

total = sum(r.get("totalIssues") or 0 for r in reports.values())

if total:
    print("Gitleaks: potential secrets detected. Values are redacted; see the Gitleaks reports.")
    sys.exit(10)

sys.exit(1 if incomplete else 0)
PYTHON
                            '''
                        )

                        if (rc == 10) {
                            unstable('Gitleaks found potential secrets. Deployment is blocked until they are resolved.')
                        } else if (rc != 0) {
                            unstable("Gitleaks scan did not complete (exit code ${rc}). Treat this result as NOT clean.")
                        }
                    }
                }
            }
        }

        // ========================================
        // 3. BUILD APPLICATION
        // ========================================

        stage('Build JAR') {

            steps {

                echo "Building BookMyTicket application..."

                sh '''
                    set +x
                    mvn() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Build JAR' mvn "$@"; }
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
                    set +x
                    mvn() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'SonarQube Analysis' mvn "$@"; }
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
                    curl() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Generate SonarQube Reports' curl "$@"; }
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
                    set +x
                    docker() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Docker Build' docker "$@"; }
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
                    set +x
                    trivy() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Trivy Image Vulnerability Scan' trivy "$@"; }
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
                    trivy() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Trivy Image Secret Scan' trivy "$@"; }
                        set +x
                        set -eu
                        umask 077

                        trap 'rm -f -- trivy-reports/image-secrets.json.tmp' EXIT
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
                    set +x
                    trivy() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Docker Configuration Scan' trivy "$@"; }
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
                    set +x
                    trivy() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Container Vulnerability Scan' trivy "$@"; }
                    docker() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Container Vulnerability Scan' docker "$@"; }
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

    "gitleaks": {
        label: {k: report.get(k) for k in ("status", "totalIssues", "scope", "scannerVersion", "reason", "exitCode", "errorMessage", "recommendation")}
        for label in ("history", "source")
        for report in [read_report("gitleaks-reports/gitleaks-" + label + ".json") or {"status": "NOT_AVAILABLE", "totalIssues": None}]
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

summary["scanErrors"] = [json.loads(f.read_text()) for f in sorted(Path("scan-diagnostics").glob("*.json"))]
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

        stage('Generate Developer HTML Reports') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set -eu
                        umask 077
                        python3 - <<'PYTHON'
import json, os, html
from pathlib import Path
from collections import Counter
out = Path('html-reports')
out.mkdir(exist_ok=True)
order = {'BLOCKER':0,'CRITICAL':0,'HIGH':1,'MAJOR':2,'MEDIUM':2,'LOW':3,'MINOR':3,'INFO':4,'UNKNOWN':5}
pages = []
problems = []
def read(path):
    try:
        return json.loads(Path(path).read_text())
    except FileNotFoundError:
        return None
    except (ValueError, OSError):
        problems.append(str(path))
        return None
def esc(value):
    if value is None or value == '': value = 'Not provided'
    return html.escape(str(value), quote=True)
def table(headers, rows):
    if not rows: return '<p>No findings in this report.</p>'
    return '<table border="1" cellpadding="6" cellspacing="0"><thead><tr>'+''.join('<th>'+esc(h)+'</th>' for h in headers)+'</tr></thead><tbody>'+''.join('<tr>'+''.join('<td>'+esc(v)+'</td>' for v in row)+'</tr>' for row in rows)+'</tbody></table>'
def page(name,title,status,body,counts=None):
    pages.append((name,title,status,counts or {}))
    (out/name).write_text('<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>'+esc(title)+'</title></head><body><h1>'+esc(title)+'</h1><p>Application: '+esc(os.getenv('APP_NAME'))+' | Build: '+esc(os.getenv('BUILD_NUMBER'))+'</p><p><strong>Status: '+esc(status)+'</strong></p>'+body+'</body></html>',encoding='utf-8')
def counts(rows): return dict(Counter(str(r[0]) for r in rows))
def sorted_rows(rows): return sorted(rows,key=lambda r:order.get(str(r[0]),5))
def missing(name,title): page(name,title,'NOT AVAILABLE','<p>Report missing or unreadable. This is not a clean scan. See <a href="scan-errors.html">scanner diagnostics</a> for recorded causes and actions.</p>')
def trivy(path,name,title,kind):
    d=read(path)
    if d is None: return missing(name,title)
    rows=[]
    for result in d.get('Results') or []:
        for v in result.get(kind) or []:
            if kind=='Vulnerabilities':
                fixed=v.get('FixedVersion')
                rows.append([v.get('Severity','UNKNOWN'),v.get('VulnerabilityID'),result.get('Target'),v.get('PkgName'),v.get('InstalledVersion'),fixed or 'No fix listed',v.get('Title'),v.get('Description'),v.get('PrimaryURL'), 'Review and upgrade to a compatible patched version; rebuild and rescan.' if fixed else 'Review vendor advisory and mitigations; track patch availability.'])
            elif kind=='Secrets':
                rows.append([v.get('Severity','UNKNOWN'),v.get('RuleID'),result.get('Target'),v.get('Category'),v.get('StartLine'),v.get('EndLine'),'Validate finding, rotate exposed credential and remove it from image/source.'])
            elif kind=='Misconfigurations':
                if str(v.get('Status','FAIL')).upper()!='FAIL': continue
                rows.append([v.get('Severity','UNKNOWN'),v.get('ID'),result.get('Target'),v.get('Title'),v.get('Description'),v.get('Message'),v.get('Resolution'),v.get('PrimaryURL')])
    headers={'Vulnerabilities':['Severity','CVE / advisory','Target','Package','Installed','Reported fixed version','Title','Description','Reference','Suggested action'],'Secrets':['Severity','Rule','Target','Category','Start line','End line','Suggested action'],'Misconfigurations':['Severity','Rule','Target','Title','Description','Finding','Resolution','Reference']}[kind]
    page(name,title,'COMPLETED', '<p>Findings: '+str(len(rows))+' (not necessarily unique vulnerabilities).</p>'+table(headers,sorted_rows(rows)),counts(rows))
sonar=read('sonar-reports/sonarqube-issues.json')
if sonar is None: missing('sonarqube-issues.html','SonarQube source issues')
else:
    rows=[]
    for v in sonar.get('issues') or []:
        impacts=v.get('impacts') or []
        severity=min((i.get('severity','UNKNOWN') for i in impacts),key=lambda s:order.get(s,5),default=v.get('severity','UNKNOWN'))
        rows.append([severity,v.get('rule'),v.get('component'),v.get('line'),v.get('message'),v.get('issueStatus',v.get('status')),v.get('effort'),', '.join(str(i.get('softwareQuality')) for i in impacts) or v.get('type'),'Review the rule and affected code; fix and rerun analysis.'])
    total=sonar.get('total',sonar.get('paging',{}).get('total',len(rows)))
    page('sonarqube-issues.html','SonarQube source issues','PARTIAL' if total>len(rows) else 'COMPLETED','<p>Showing '+esc(len(rows))+' of '+esc(total)+' reported issues. Counts below cover retrieved entries.</p>'+table(['Severity','Rule','File','Line','Exact issue','Status','Effort','Quality impact','Suggested action'],sorted_rows(rows)),counts(rows))
gate=read('sonar-reports/sonarqube-quality-gate.json')
if gate is None: missing('sonarqube-quality-gate.html','SonarQube Quality Gate')
else:
    g=gate.get('projectStatus',{})
    page('sonarqube-quality-gate.html','SonarQube Quality Gate',g.get('status','UNKNOWN'),'<p>Only configured conditions are evaluated. A pass does not mean issue-free code.</p>'+table(['Metric','Comparator','Failure threshold','Actual','Status'],[[v.get('metricKey'),v.get('comparator'),v.get('errorThreshold'),v.get('actualValue'),v.get('status')] for v in g.get('conditions',[])]))
m=read('sonar-reports/sonarqube-metrics.json')
if m is None: missing('sonarqube-metrics.html','SonarQube metrics')
else: page('sonarqube-metrics.html','SonarQube metrics','COMPLETED',table(['Metric','Value'],[[v.get('metric'),v.get('value')] for v in m.get('component',{}).get('measures',[])]))
h=read('sonar-reports/sonarqube-security-hotspots.json')
if h is None: missing('sonarqube-hotspots.html','SonarQube security hotspots')
else:
    items=h.get('hotspots') or []
    total=h.get('paging',{}).get('total',len(items))
    page('sonarqube-hotspots.html','SonarQube security hotspots','PARTIAL' if total>len(items) else 'COMPLETED','<p>Showing '+esc(len(items))+' of '+esc(total)+'. Hotspots require manual review, not automatic classification as vulnerabilities.</p>'+table(['File','Line','Message','Review priority','Status'],[[v.get('component'),v.get('line'),v.get('message'),v.get('vulnerabilityProbability'),v.get('status')] for v in items]))
trivy('trivy-reports/image-vulnerabilities.json','image-vulnerabilities.html','Image vulnerabilities','Vulnerabilities')
trivy('trivy-reports/image-secrets.json','image-secrets.html','Image secrets (redacted)','Secrets')
trivy('trivy-reports/docker-misconfigurations.json','docker-misconfigurations.html','Docker / infrastructure misconfigurations','Misconfigurations')
a=read('container-reports/container-issues.json')
if a is None: missing('container-issues.html','Container configuration audit')
else:
    rows=[[v.get('severity'),c.get('container'),v.get('id'),v.get('issue'),v.get('recommendation')] for c in a.get('containers',[]) for v in c.get('issues',[])]
    page('container-issues.html','Container configuration audit',a.get('status','UNKNOWN'),'<p>'+esc(a.get('reason','Custom configuration checks; not runtime threat detection.'))+' | Containers scanned: '+esc(a.get('containersScanned'))+'</p>'+table(['Severity','Container','Rule','Issue','Recommendation'],sorted_rows(rows)),counts(rows))
files=sorted(Path('container-reports').glob('*-vulnerabilities.json'))
for i,f in enumerate(files): trivy(f,'container-vulnerabilities-'+str(i+1)+'.html','Container backing image: '+f.stem,'Vulnerabilities')
if not files:
    s=read('container-reports/container-scan-status.json')
    page('container-vulnerabilities.html','Container backing image vulnerabilities',s.get('status','UNKNOWN') if s else 'NOT AVAILABLE','<p>'+esc(s.get('reason') if s else 'No successful container image reports. Check console.')+'</p>')
for label in ('history','source'):
    name='gitleaks-'+label+'.html'
    title='Gitleaks '+label+' secret findings'
    d=read('gitleaks-reports/gitleaks-'+label+'.json')
    if d is None:
        missing(name,title)
        continue
    rows=[[v.get('RuleID'),v.get('Description'),v.get('File'),v.get('StartLine'),v.get('EndLine'),v.get('Commit'),v.get('Fingerprint'),'Potential exposed credential. Rotate or revoke confirmed secrets, remove them from source and keep them in a secrets manager. A secret found in history stays exposed until it is rotated, even after the file is fixed. Confirmed false positives: add the fingerprint to .gitleaksignore.'] for v in d.get('findings',[])]
    body='<p>Scope: '+esc(d.get('scope'))+' | Findings: '+esc(d.get('totalIssues'))+' | Scanner: '+esc(d.get('scannerVersion'))+'</p><p>'+esc(d.get('reason','Secret values are redacted and omitted. History and source counts may overlap.'))+'</p>'
    if d.get('status') == 'ERROR':
        body += table(['Exit code','Why scan failed','Recommended action'], [[d.get('exitCode'),d.get('errorMessage'),d.get('recommendation')]])
    if d.get('status') in ('COMPLETED','PARTIAL','FINDINGS'):
        body+=table(['Rule','Rule description','Affected file','Start line','End line','Commit','Fingerprint','Risk and recommended action'],rows)
    page(name,title,d.get('status','UNKNOWN'),body,{'Findings':len(rows)} if d.get('totalIssues') is not None else {})
diagnostics=[read(f) for f in sorted(Path('scan-diagnostics').glob('*.json'))]
diagnostics=[d for d in diagnostics if d]
page('scan-errors.html','Scanner execution errors','ERROR' if diagnostics else 'NO RECORDED ERRORS',table(['Tool','Stage','Exit code','Why it failed','Recommended action'],[[d.get('tool'),d.get('stage'),d.get('exitCode'),d.get('errorMessage'),d.get('recommendation')] for d in diagnostics]) if diagnostics else '<p>No command failures recorded. Missing or skipped scans must still be reviewed.</p>')
links=''.join('<li><a href="'+esc(n)+'">'+esc(t)+'</a> — '+esc(s)+' — '+esc(', '.join(k+': '+str(v) for k,v in c.items()) or 'See report')+'</li>' for n,t,s,c in pages)
page('security-summary.html','Security dashboard','REPORT ONLY','<p>Findings do not automatically block deployment. Missing or skipped reports are not evidence of safety. Container image findings may overlap with application image findings.</p><ul>'+links+'</ul>')
if problems: raise SystemExit('One or more JSON reports could not be parsed.')
PYTHON
                    '''
                    script { env.HTML_REPORTS_READY = 'true' }
                }
            }
        }

        stage('Publish Developer HTML Reports') {
            when { expression { env.HTML_REPORTS_READY == 'true' } }
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    publishHTML(target: [
                        reportDir: 'html-reports',
                        reportFiles: 'security-summary.html',
                        reportName: 'Security Dashboard',
                        keepAll: true,
                        alwaysLinkToLastBuild: true,
                        allowMissing: false
                    ])
                }
            }
        }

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

            script {
                if (fileExists('scan-diagnostics/build-number') && readFile('scan-diagnostics/build-number').trim() == env.BUILD_NUMBER) {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set +x
                        umask 077
                        python3 - <<'PYFINAL'
import json, html, os
from pathlib import Path
root=Path('scan-diagnostics')
records=[json.loads(f.read_text()) for f in sorted(root.glob('*.json')) if f.name!='scan-errors.json']
expected={'SonarQube issues':'sonar-reports/sonarqube-issues.json','SonarQube gate':'sonar-reports/sonarqube-quality-gate.json','SonarQube metrics':'sonar-reports/sonarqube-metrics.json','SonarQube hotspots':'sonar-reports/sonarqube-security-hotspots.json','Trivy image vulnerabilities':'trivy-reports/image-vulnerabilities.json','Trivy image secrets':'trivy-reports/image-secrets.json','Trivy configuration':'trivy-reports/docker-misconfigurations.json','Gitleaks history':'gitleaks-reports/gitleaks-history.json','Gitleaks source':'gitleaks-reports/gitleaks-source.json','Container audit':'container-reports/container-issues.json'}
for stage,path in expected.items():
    if not Path(path).is_file():
        records.append(dict(tool=stage,stage=stage,status='NOT_AVAILABLE',exitCode=None,errorMessage='Expected report missing; scan may have failed or not run',recommendation='Review earlier stage diagnostics and Jenkins console.',totalIssues=None))
summary=Path('security-summary.json')
if summary.is_file():
    data=json.loads(summary.read_text()); data['scanErrors']=records
    summary.write_text(json.dumps(data,indent=2))
(root/'scan-errors.json').write_text(json.dumps({'buildNumber':os.getenv('BUILD_NUMBER'),'diagnostics':records},indent=2))
out=Path('html-reports'); out.mkdir(exist_ok=True)
def esc(v): return html.escape(str(v if v is not None else 'Unavailable'),quote=True)
rows=''.join('<tr>'+''.join('<td>'+esc(d.get(k))+'</td>' for k in ('tool','stage','status','exitCode','errorMessage','recommendation'))+'</tr>' for d in records)
(out/'scan-errors.html').write_text('<!doctype html><html><meta charset="utf-8"><title>Scan diagnostics</title><h1>Scan diagnostics</h1><p>Sanitized classifications; raw logs are not published. Missing reports are not clean scans.</p><table border="1" cellpadding="6"><tr><th>Tool</th><th>Stage</th><th>Status</th><th>Exit code</th><th>Why it failed</th><th>Recommended action</th></tr>'+rows+'</table></html>')
PYFINAL
                    '''
                    }
                }
            }

            archiveArtifacts(
                artifacts: 'gitleaks-reports/*.json,sonar-reports/*.json,trivy-reports/*.json,container-reports/*.json,security-summary.json,html-reports/*.html,scan-diagnostics/*.json',
                allowEmptyArchive: true,
                fingerprint: true
            )

            script {
                if (fileExists('html-reports/scan-errors.html')) {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                        publishHTML(target: [reportDir: 'html-reports', reportFiles: 'scan-errors.html', reportName: 'Scanner Diagnostics', keepAll: true, alwaysLinkToLastBuild: true, allowMissing: false])
                    }
                }
            }
            echo "Pipeline execution completed."
            echo "Check Jenkins artifacts for security reports."
        }

        success {

            echo "Pipeline completed successfully."
            echo "Review Security Dashboard and archived JSON/HTML reports."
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
