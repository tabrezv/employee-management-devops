```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'employee-management'
        IMAGE_TAG = "${BUILD_NUMBER}"
        CONTAINER_NAME = 'employee-management'
        DB_PASSWORD = credentials('employee-db-password')
    }

    stages {

        // Stage 1: Checkout
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        // Stage 2: Build and Test
        stage('Build and Test') {
            steps {
                sh './mvnw -B clean verify'
            }
        }

        // Stage 3: Archive Artifact
        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }

        // Stage 4: Build Docker Image
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        // Stage 5: Push Docker Image to Docker Hub
        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        docker tag "${IMAGE_NAME}:${IMAGE_TAG}" \
                            "$DOCKER_USER/employee-management:${IMAGE_TAG}"

                        docker push "$DOCKER_USER/employee-management:${IMAGE_TAG}"
                    '''
                }
            }
        }

        // Stage 6: Deploy and Verify
        stage('Deploy and Verify') {
            steps {
                sh '''
                    set +x

                    CANDIDATE="${CONTAINER_NAME}-candidate-${BUILD_NUMBER}"

                    PREVIOUS_IMAGE=$(docker inspect \
                        --format='{{.Config.Image}}' \
                        "${CONTAINER_NAME}" 2>/dev/null || true)

                    echo "Previous image: ${PREVIOUS_IMAGE:-none}"

                    wait_for_health() {
                        for i in $(seq 1 15); do
                            if curl -fsS "$1" >/dev/null; then
                                return 0
                            fi
                            sleep 2
                        done
                        return 1
                    }

                    rollback() {
                        echo "Restoring previous version"

                        docker rm -f "${CONTAINER_NAME}" 2>/dev/null || true

                        if [ -z "$PREVIOUS_IMAGE" ]; then
                            echo "No previous image available"
                            return 1
                        fi

                        docker run -d \
                            --name "${CONTAINER_NAME}" \
                            -p 8081:8081 \
                            -e DB_URL=jdbc:postgresql://host.docker.internal:5432/employee_db \
                            -e DB_USERNAME=employee_user \
                            -e DB_PASSWORD \
                            "$PREVIOUS_IMAGE" || return 1

                        wait_for_health http://localhost:8081/actuator/health
                    }

                    docker rm -f "$CANDIDATE" 2>/dev/null || true

                    echo "Starting candidate container"

                    docker run -d \
                        --name "$CANDIDATE" \
                        -p 8082:8081 \
                        -e DB_URL=jdbc:postgresql://host.docker.internal:5432/employee_db \
                        -e DB_USERNAME=employee_user \
                        -e DB_PASSWORD \
                        "${IMAGE_NAME}:${IMAGE_TAG}"

                    if ! wait_for_health http://localhost:8082/actuator/health; then
                        echo "Candidate health check failed"
                        docker logs "$CANDIDATE" || true
                        docker rm -f "$CANDIDATE" || true
                        echo "Previous application remains running"
                        exit 1
                    fi

                    echo "Candidate is healthy"

                    docker rm -f "$CANDIDATE"

                    docker rm -f "${CONTAINER_NAME}" || true

                    echo "Deploying new production version"

                    if ! docker run -d \
                        --name "${CONTAINER_NAME}" \
                        -p 8081:8081 \
                        -e DB_URL=jdbc:postgresql://host.docker.internal:5432/employee_db \
                        -e DB_USERNAME=employee_user \
                        -e DB_PASSWORD \
                        "${IMAGE_NAME}:${IMAGE_TAG}"; then

                        rollback
                        exit 1
                    fi

                    if wait_for_health http://localhost:8081/actuator/health; then
                        echo "Deployment successful!"
                    else
                        echo "Production health check failed"
                        docker logs "${CONTAINER_NAME}" || true

                        if rollback; then
                            echo "Rollback successful"
                        else
                            echo "CRITICAL: Rollback failed"
                        fi

                        exit 1
                    fi
                '''
            }
        }
    }

    // Post-build actions
    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console logs.'
        }
    }
}
```