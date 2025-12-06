pipeline {
    agent any
    
    environment {
        APP_PORT = '5000'
        MONGO_PORT = '27017'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo '📥 Checking out code from GitHub...'
                git branch: 'main',
                    credentialsId: 'github-pat',
                    url: 'https://github.com/Ayeshaabbasi21/todo-jenkins.git'
            }
        }
        
        stage('Setup Application') {
            steps {
                script {
                    echo '🔧 Setting up application environment...'
                    
                    // Kill existing processes
                    sh '''
                        echo "Cleaning up existing processes..."
                        lsof -t -i:5000 | xargs kill -9 2>/dev/null || true
                        lsof -t -i:27017 | xargs kill -9 2>/dev/null || true
                    '''
                    
                    // Install dependencies
                    sh 'npm install'
                    
                    // Start MongoDB
                    sh '''
                        sudo systemctl start mongod
                        sleep 5
                    '''
                    
                    // Start application
                    sh '''
                        nohup npm start > app.log 2>&1 &
                        echo $! > app.pid
                    '''
                    
                    // Wait for application to be ready
                    echo 'Waiting for application to be ready...'
                    def maxAttempts = 30
                    def attempt = 0
                    def appReady = false
                    
                    while (attempt < maxAttempts && !appReady) {
                        attempt++
                        try {
                            sh 'curl -f http://localhost:5000 > /dev/null 2>&1'
                            appReady = true
                            echo "✅ Application started successfully on attempt ${attempt}"
                        } catch (Exception e) {
                            echo "⏳ Attempt ${attempt}/${maxAttempts}: Application not ready yet..."
                            sleep(2)
                        }
                    }
                    
                    if (!appReady) {
                        error("❌ Failed to start application after ${maxAttempts} attempts")
                    }
                }
            }
        }
        
        stage('Build Test Container') {
            steps {
                echo '🐳 Building Docker container for Selenium tests...'
                sh 'docker build -t todo-selenium-tests .'
            }
        }
        
        stage('Run Selenium Tests') {
            steps {
                echo '🧪 Running Selenium tests in Docker container...'
                sh '''
                    mkdir -p test-results
                    chmod 777 test-results
                    
                    docker run --rm --network=host \
                      -v $(pwd)/test-results:/app/test-results \
                      todo-selenium-tests || echo "Tests completed"
                '''
            }
        }
    }
    
    post {
        always {
            script {
                echo '🧹 Cleaning up application...'
                sh '''
                    if [ -f app.pid ]; then
                        kill -9 $(cat app.pid) 2>/dev/null || true
                        rm -f app.pid
                    fi
                    lsof -t -i:5000 | xargs kill -9 2>/dev/null || true
                '''
                
                // Get Git commit information
                try {
                    env.GIT_COMMIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.GIT_COMMIT_MSG = sh(script: 'git log -1 --pretty=%B', returnStdout: true).trim()
                    env.GIT_AUTHOR_NAME = sh(script: 'git log -1 --pretty=%an', returnStdout: true).trim()
                    env.GIT_AUTHOR_EMAIL = sh(script: 'git log -1 --pretty=%ae', returnStdout: true).trim()
                } catch (Exception e) {
                    env.GIT_COMMIT_SHORT = 'N/A'
                    env.GIT_COMMIT_MSG = 'N/A'
                    env.GIT_AUTHOR_NAME = 'Unknown'
                    env.GIT_AUTHOR_EMAIL = 'ayesha13abbasi@gmail.com'
                }
                
                // Get test results using safer method
                def testResults = ''
                try {
                    testResults = sh(script: '''
                        if [ -f test-results/results.xml ]; then
                            grep -oP 'tests="\\K[0-9]+' test-results/results.xml | head -1
                        else
                            echo "0"
                        fi
                    ''', returnStdout: true).trim()
                } catch (Exception e) {
                    testResults = '0'
                }
                
                def totalTests = testResults ?: '0'
                def buildStatus = currentBuild.currentResult
                def statusColor = buildStatus == 'SUCCESS' ? '#4CAF50' : '#f44336'
                def statusEmoji = buildStatus == 'SUCCESS' ? '✅' : '❌'
                
                echo "Commit: ${env.GIT_COMMIT_SHORT} by ${env.GIT_AUTHOR_NAME}"
                echo "Sending email to: ${env.GIT_AUTHOR_EMAIL}"
            }
            
            // Publish JUnit test results
            junit allowEmptyResults: true, testResults: 'test-results/*.xml'
            
            // Archive test results
            archiveArtifacts artifacts: 'test-results/*.xml, app.log', allowEmptyArchive: true
            
            // Send email notification using simpler approach
            script {
                def buildStatus = currentBuild.currentResult
                def statusColor = buildStatus == 'SUCCESS' ? '#4CAF50' : '#f44336'
                def statusEmoji = buildStatus == 'SUCCESS' ? '✅' : '❌'
                
                // Get test summary from JUnit plugin
                def testSummary = ''
                try {
                    def summary = junit(testResults: 'test-results/*.xml', allowEmptyResults: true)
                    testSummary = """
                        <tr><th>Total Tests</th><td>${summary.totalCount ?: 0}</td></tr>
                        <tr><th>Passed ✓</th><td style="color: green; font-weight: bold;">${summary.passCount ?: 0}</td></tr>
                        <tr><th>Failed ✗</th><td style="color: red; font-weight: bold;">${summary.failCount ?: 0}</td></tr>
                        <tr><th>Skipped</th><td>${summary.skipCount ?: 0}</td></tr>
                    """
                } catch (Exception e) {
                    testSummary = '<tr><th>Test Results</th><td>Check Jenkins for details</td></tr>'
                }
                
                emailext (
                    subject: "${statusEmoji} Jenkins Build ${buildStatus}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    body: """
                        <html>
                        <head>
                            <style>
                                body {
                                    font-family: 'Segoe UI', Arial, sans-serif;
                                    margin: 0;
                                    padding: 0;
                                    background-color: #f5f5f5;
                                }
                                .container {
                                    max-width: 800px;
                                    margin: 20px auto;
                                    background-color: white;
                                    border-radius: 8px;
                                    overflow: hidden;
                                    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
                                }
                                .header {
                                    background-color: ${statusColor};
                                    color: white;
                                    padding: 30px;
                                    text-align: center;
                                }
                                .header h1 {
                                    margin: 0;
                                    font-size: 28px;
                                }
                                .content {
                                    padding: 30px;
                                }
                                .section {
                                    margin-bottom: 25px;
                                }
                                .section h2 {
                                    color: #333;
                                    border-bottom: 2px solid #e0e0e0;
                                    padding-bottom: 10px;
                                    margin-bottom: 15px;
                                    font-size: 20px;
                                }
                                table {
                                    width: 100%;
                                    border-collapse: collapse;
                                    margin: 15px 0;
                                }
                                th, td {
                                    padding: 12px;
                                    text-align: left;
                                    border-bottom: 1px solid #e0e0e0;
                                }
                                th {
                                    background-color: #f8f9fa;
                                    font-weight: 600;
                                    color: #555;
                                    width: 40%;
                                }
                                td {
                                    color: #333;
                                }
                                .btn {
                                    display: inline-block;
                                    padding: 12px 24px;
                                    margin: 5px;
                                    background-color: #2196F3;
                                    color: white !important;
                                    text-decoration: none;
                                    border-radius: 4px;
                                    font-weight: 500;
                                }
                                .footer {
                                    background-color: #f8f9fa;
                                    padding: 20px;
                                    text-align: center;
                                    color: #666;
                                    font-size: 12px;
                                }
                                .commit-box {
                                    background-color: #f8f9fa;
                                    padding: 15px;
                                    border-radius: 4px;
                                    border-left: 4px solid #2196F3;
                                    margin: 15px 0;
                                }
                            </style>
                        </head>
                        <body>
                            <div class="container">
                                <div class="header">
                                    <h1>${statusEmoji} Build ${buildStatus}</h1>
                                    <p style="margin: 10px 0 0 0; font-size: 16px;">
                                        ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}
                                    </p>
                                </div>
                                
                                <div class="content">
                                    <!-- Test Results Summary -->
                                    <div class="section">
                                        <h2>📊 Test Results Summary</h2>
                                        <table>
                                            ${testSummary}
                                        </table>
                                    </div>
                                    
                                    <!-- Build Information -->
                                    <div class="section">
                                        <h2>🔧 Build Information</h2>
                                        <table>
                                            <tr>
                                                <th>Project Name</th>
                                                <td>${env.JOB_NAME}</td>
                                            </tr>
                                            <tr>
                                                <th>Build Number</th>
                                                <td>#${env.BUILD_NUMBER}</td>
                                            </tr>
                                            <tr>
                                                <th>Build Status</th>
                                                <td><strong style="color: ${statusColor}">${buildStatus}</strong></td>
                                            </tr>
                                            <tr>
                                                <th>Build Duration</th>
                                                <td>${currentBuild.durationString.replace(' and counting', '')}</td>
                                            </tr>
                                        </table>
                                    </div>
                                    
                                    <!-- Git Commit Information -->
                                    <div class="section">
                                        <h2>📝 Git Commit Details</h2>
                                        <div class="commit-box">
                                            <table style="margin: 0;">
                                                <tr>
                                                    <th style="border: none; background: none;">Commit ID</th>
                                                    <td style="border: none;"><code>${env.GIT_COMMIT_SHORT}</code></td>
                                                </tr>
                                                <tr>
                                                    <th style="border: none; background: none;">Author</th>
                                                    <td style="border: none;">${env.GIT_AUTHOR_NAME}</td>
                                                </tr>
                                                <tr>
                                                    <th style="border: none; background: none;">Email</th>
                                                    <td style="border: none;">${env.GIT_AUTHOR_EMAIL}</td>
                                                </tr>
                                                <tr>
                                                    <th style="border: none; background: none;">Message</th>
                                                    <td style="border: none;"><em>${env.GIT_COMMIT_MSG}</em></td>
                                                </tr>
                                            </table>
                                        </div>
                                    </div>
                                    
                                    <!-- Quick Actions -->
                                    <div class="section">
                                        <h2>🔗 Quick Actions</h2>
                                        <div style="text-align: center; padding: 10px 0;">
                                            <a href="${env.BUILD_URL}" class="btn">View Build</a>
                                            <a href="${env.BUILD_URL}console" class="btn">Console Output</a>
                                            <a href="${env.BUILD_URL}testReport" class="btn">Test Report</a>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="footer">
                                    <p><strong>🤖 Automated CI/CD Pipeline Notification</strong></p>
                                    <p>This email was sent automatically when code was pushed to the repository.</p>
                                    <p>If you did not push this commit, please check your repository.</p>
                                </div>
                            </div>
                        </body>
                        </html>
                    """,
                    to: "${env.GIT_AUTHOR_EMAIL}",
                    from: 'jenkins@yourdomain.com',
                    replyTo: 'jenkins@yourdomain.com',
                    mimeType: 'text/html',
                    attachmentsPattern: 'test-results/*.xml',
                    attachLog: false
                )
                
                echo "📧 Email sent to: ${env.GIT_AUTHOR_EMAIL}"
            }
        }
        
        success {
            echo '✅ Pipeline completed successfully!'
        }
        
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}