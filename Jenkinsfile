pipeline {
    agent any
    tools {
        jdk 'jdk21'
        maven 'maven'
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
        GITLEAKS_IMAGE = "ghcr.io/gitleaks/gitleaks:v8.30.1"
    }
    stages {

        stage('Verify CI Tools') {
            steps {
                dir('scan-diagnostics') { deleteDir() }
                sh '''
                    set -eu
                    hostname
                    whoami
                    java -version
                    javac -version
                    mvn -version
                    docker --version
                    python3 --version
                '''
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh 'trivy --version'
                }
            }
        }

        stage('Git Checkout') {
            steps {
                checkout scm
                script {
                    env.SONAR_ANALYSIS_OK = 'false'
                    env.SONAR_GATE_READY = 'false'
                    env.HTML_REPORTS_READY = 'false'
                }
                dir('gitleaks-reports') { deleteDir() }
                dir('html-reports') { deleteDir() }
                sh 'rm -f -- security-summary.json'
                sh '''
                    set -eu
                    umask 077
                    mkdir -p scan-diagnostics
                    printf '%s' "$BUILD_NUMBER" > scan-diagnostics/build-number
                    cp ci/runner.py scan-diagnostics/runner.py
                '''
                dir('sonar-reports') { deleteDir() }
                dir('trivy-reports') { deleteDir() }
                dir('container-reports') { deleteDir() }
                sh '''
                    umask 077
                    mkdir -p gitleaks-reports
                    mkdir -p sonar-reports
                    mkdir -p trivy-reports
                    mkdir -p container-reports
                '''
            }
        }
        // Scan fetched Git history and committed source; findings are report-only.

        stage('Gitleaks Secret Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    script {
                        def rc = sh(
                            returnStatus: true,
                            script: '''
                                set +x
                                set -u
                                umask 077
                                python3 ci/gitleaks.py
                            '''
                        )
                        if (rc == 10) {
                            echo 'Gitleaks completed with findings. Review JSON and HTML reports.'
                        } else if (rc != 0) {
                            unstable("Gitleaks scan did not complete (exit code ${rc}). Treat this result as NOT clean.")
                        } else {
                            echo 'Gitleaks completed with no findings.'
                        }
                    }
                }
            }
        }

        stage('Maven Build') {
            steps {
                echo "Building BookMyTicket application..."
                sh '''
                    set +x
                    mvn() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Maven Build' mvn "$@"; }
                    mvn -B -ntp clean package -DskipTests
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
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

        stage('SonarQube Quality Gate') {
            when {
                expression {
                    env.SONAR_ANALYSIS_OK == 'true'
                }
            }
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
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

        stage('SonarQube JSON Reports') {
            when {
                expression {
                    env.SONAR_GATE_READY == 'true'
                }
            }
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    withSonarQubeEnv(
                        installationName: "${SONAR_SERVER}",
                        envOnly: true
                    ) {
                        dir('sonar-reports') {
                            sh '''
                                set +x
                                curl() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'SonarQube JSON Reports' curl "$@"; }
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

        stage('Docker Image Build') {
            steps {
                sh '''
                    set +x
                    docker() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Docker Image Build' docker "$@"; }
                    set -eu
                    docker build \
                        -t "$DOCKER_IMAGE:$BUILD_NUMBER" \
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

        stage('Trivy Image Vulnerability Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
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

        stage('Trivy Image Secret Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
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
                            python3 ci/trivy_secrets.py
                            echo "Image secret scan completed."
                    '''
                }
            }
        }

        stage('Trivy Configuration Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set +x
                        trivy() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Trivy Configuration Scan' trivy "$@"; }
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

        stage('Trivy Container Image Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set +x
                        trivy() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Trivy Container Image Scan' trivy "$@"; }
                        docker() { command python3 "$WORKSPACE/scan-diagnostics/runner.py" 'Trivy Container Image Scan' docker "$@"; }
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

        stage('Docker Container Security Audit') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set -eu
                        umask 077
                        python3 ci/container_audit.py
                    '''
                }
            }
        }

        stage('Generate JSON Summary') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set -eu
                        umask 077
                        python3 ci/summary.py
                    '''
                }
            }
        }

        stage('Generate HTML Reports') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set -eu
                        umask 077
                        python3 ci/html_reports.py
                    '''
                    script { env.HTML_REPORTS_READY = 'true' }
                }
            }
        }

        stage('Publish Security Dashboard') {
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
    }
    // Archive current-build reports
    post {
        always {
            script {
                if (fileExists('scan-diagnostics/build-number') && readFile('scan-diagnostics/build-number').trim() == env.BUILD_NUMBER) {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                    sh '''
                        set +x
                        umask 077
                        python3 ci/finalize.py
                    '''
                    }
                    archiveArtifacts(
                        artifacts: 'gitleaks-reports/*.json,sonar-reports/*.json,trivy-reports/*.json,container-reports/*.json,security-summary.json,html-reports/*.html,scan-diagnostics/*.json',
                        allowEmptyArchive: true,
                        fingerprint: true
                    )
                if (fileExists('html-reports/scan-errors.html')) {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                        publishHTML(target: [reportDir: 'html-reports', reportFiles: 'scan-errors.html', reportName: 'Scanner Diagnostics', keepAll: true, alwaysLinkToLastBuild: true, allowMissing: false])
                    }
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
            echo "Pipeline completed with incomplete scans or other warnings."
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
