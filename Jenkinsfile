pipeline {
    agent any

    environment {
        ANSIBLE_CONFIG = "${WORKSPACE}/ansible/ansible.cfg"
        ANSIBLE_HOST_KEY_CHECKING = 'True'
        ANSIBLE_BECOME_PASS = credentials('vm-sudo-password')
    }

    stages {
        stage('Подготовка окружения') {
            steps {
                ansiblePlaybook(
                    playbook: 'ansible/firstPlaybook.yml',
                    inventory: 'ansible/inventory/stend1/hosts',
                    credentialsId: 'vm-ssh-key',
                    tags: 'deploy'
                )
            }
        }

        stage('Запуск приложений') {
            steps {
                ansiblePlaybook(
                    playbook: 'ansible/firstPlaybook.yml',
                    inventory: 'ansible/inventory/stend1/hosts',
                    credentialsId: 'vm-ssh-key',
                    tags: 'start'
                )
            }
        }
    }
}
