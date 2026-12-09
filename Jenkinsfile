
    agent any

    parameters {
        // Set to Build / Test / Deploy to force that stage to fail (to observe failure reporting)
        choice(name: 'FAIL_STAGE', choices: ['None', 'Build', 'Test', 'Deploy'],
               description: 'Deliberately fail a stage')
        string(name: 'DEPLOY_DIR', defaultValue: 'C:\\Users\\Public\\portfolio-deploy',
               description: 'Folder the site is published to')
    }

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/jaimilshah/devops-portfolio-website', branch: 'main'          // clones the GitHub repo configured on the job
            }
        }

        stage('Build') {
            steps {
                bat '''
                    if exist package.json (
                        call npm ci
                        call npm run build
                    ) else (
                        if not exist dist mkdir dist
                        xcopy /I /Y /Q *.html dist >nul
                            xcopy /I /Y /Q *.css dist >nul
                        if exist css    xcopy /E /I /Y /Q css    dist\\css    >nul
                        if exist js     xcopy /E /I /Y /Q js     dist\\js     >nul
                        if exist images xcopy /E /I /Y /Q images dist\\images >nul
                    )
                '''
                script { if (params.FAIL_STAGE == 'Build') { error 'Simulated build failure' } }
            }
        }

        stage('Test') {
            steps {
                bat '''
                    if exist package.json (
                        call npm test --if-present
                    ) else (
                        if not exist dist\\index.html (echo index.html missing & exit /b 1)
                    )
                '''
                script { if (params.FAIL_STAGE == 'Test') { error 'Simulated test failure' } }
            }
        }

        stage('Deploy') {
            when { expression { env.BRANCH_NAME == null || env.BRANCH_NAME == 'main' } }  // publish only from main (works in plain and multibranch jobs)
            steps {
                script { if (params.FAIL_STAGE == 'Deploy') { error 'Simulated deploy failure' } }
                // robocopy exit codes 0-7 mean success
                bat '''
                    if "%DEPLOY_DIR%"=="" set DEPLOY_DIR=C:\\Users\\Public\\portfolio-deploy
                    robocopy dist "%DEPLOY_DIR%" /MIR /NFL /NDL /NJH /NJS
                    if %ERRORLEVEL% GEQ 8 exit /b 1
                    exit /b 0
                '''
            }
        }
    }

    post {
        success { echo 'SUCCESS: portfolio built, tested and deployed.' }
        failure { echo "FAILURE: pipeline failed in stage - check the red stage in Stage View." }
        always  { archiveArtifacts artifacts: 'dist/**', allowEmptyArchive: true }
    }
}
