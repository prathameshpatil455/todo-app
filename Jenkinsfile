// ═══════════════════════════════════════════════════════════════
//  RVCE Todo App — Jenkins Declarative Pipeline (Lab Demo)
// ═══════════════════════════════════════════════════════════════

pipeline {
    agent any

    stages {

        // ───────────────────────────────────────────────
        // Stage 1: Checkout
        // ───────────────────────────────────────────────
        stage('Checkout') {
            steps {
                echo '📥 Checking out source code...'
                checkout scm

                echo '📋 Repository Information'
                echo "Workspace: ${WORKSPACE}"
            }
        }

        // ───────────────────────────────────────────────
        // Stage 2: Verify Project Structure
        // ───────────────────────────────────────────────
        stage('Verify Project Structure') {
            steps {
                script {

                    echo '🔍 Verifying repository structure...'

                    def requiredFiles = [
                        'package.json',
                        'Dockerfile',
                        'docker-compose.yml',
                        'README.md',
                        'Jenkinsfile'
                    ]

                    requiredFiles.each { file ->
                        if (!fileExists(file)) {
                            error("❌ Missing required file: ${file}")
                        }
                    }

                    def requiredDirectories = [
                        'client',
                        'server'
                    ]

                    requiredDirectories.each { dir ->
                        if (!fileExists(dir)) {
                            error("❌ Missing required directory: ${dir}")
                        }
                    }

                    echo "✅ Repository structure verified successfully."
                }
            }
        }

        // ───────────────────────────────────────────────
        // Stage 3: Verify Jenkins Environment
        // ───────────────────────────────────────────────
        stage('Verify Jenkins Environment') {
            steps {
                script {
                    if (isUnix()) {

                        sh '''
                        echo "====================================="
                        echo " Jenkins Environment"
                        echo "====================================="

                        echo "PATH:"
                        echo $PATH
                        echo ""

                        echo "Git:"
                        which git || true
                        git --version || true
                        echo ""

                        echo "Node:"
                        which node || true
                        node -v || true
                        echo ""

                        echo "NPM:"
                        which npm || true
                        npm -v || true
                        echo ""
                        '''

                        sh '''
                        if ! command -v node >/dev/null 2>&1; then
                            echo "❌ Node.js is not installed or not available in PATH."
                            exit 1
                        fi

                        if ! command -v npm >/dev/null 2>&1; then
                            echo "❌ npm is not installed or not available in PATH."
                            exit 1
                        fi
                        '''

                    } else {

                        bat '''
                        where node
                        node -v
                        where npm
                        npm -v
                        where git
                        git --version
                        '''
                    }
                }
            }
        }

        // ───────────────────────────────────────────────
        // Stage 4: Install Backend Dependencies
        // ───────────────────────────────────────────────
        stage('Install Server Dependencies') {
            steps {
                dir('server') {
                    script {
                        if (isUnix()) {
                            sh '''
                            echo "Installing server dependencies..."
                            npm install
                            '''
                        } else {
                            bat '''
                            echo Installing server dependencies...
                            npm install
                            '''
                        }
                    }
                }
            }
        }

        // ───────────────────────────────────────────────
        // Stage 5: Install Frontend Dependencies
        // ───────────────────────────────────────────────
        stage('Install Client Dependencies') {
            steps {
                dir('client') {
                    script {
                        if (isUnix()) {
                            sh '''
                            echo "Installing client dependencies..."
                            npm install
                            '''
                        } else {
                            bat '''
                            echo Installing client dependencies...
                            npm install
                            '''
                        }
                    }
                }
            }
        }

        // ───────────────────────────────────────────────
        // Stage 6: Final Verification
        // ───────────────────────────────────────────────
        stage('Verify Application') {
            steps {

                echo '====================================='
                echo 'Repository Verified Successfully'
                echo '====================================='

                echo '✔ Frontend Found'
                echo '✔ Backend Found'
                echo '✔ Docker Configuration Found'
                echo '✔ Jenkinsfile Found'
                echo '✔ Dependencies Installed'
                echo '✔ Project Ready for Deployment'
            }
        }

        // ───────────────────────────────────────────────
        // Stage 7: Complete
        // ───────────────────────────────────────────────
        stage('Pipeline Complete') {
            steps {
                echo '''
====================================
 BUILD SUCCESSFUL
====================================

✔ GitHub Integration

✔ Repository Checkout

✔ Repository Structure Verified

✔ Jenkins Environment Verified

✔ Backend Dependencies Installed

✔ Frontend Dependencies Installed

✔ Project Ready for Deployment

====================================
'''
            }
        }
    }

    post {

        success {
            echo '✅ Pipeline completed successfully.'
        }

        failure {
            echo '''
====================================
❌ BUILD FAILED
====================================

Common reasons:

1. Node.js is not installed.

2. npm is not installed.

3. Node.js is not configured in Jenkins PATH.

4. package.json is missing.

5. Internet connection unavailable.

====================================
'''
        }

        always {
            echo "Finished at: ${new Date()}"
        }
    }
}
