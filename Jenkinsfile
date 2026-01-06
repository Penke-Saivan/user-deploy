@Library('jenkins-shared-library') _

// Parameters must be declared before any pipeline logic executes
properties([
  parameters([
    string(name: 'appVersion',   description: 'Enter Application version'),
    choice(name: 'DEPLOY_TO', choices: ['dev', 'qa', 'prod'], description: 'Target environment')
  ])
])

// Build configMap from params (with safe defaults)
def configMap = [
  project    : "roboshop",
  component  : "user",
  DEPLOY_TO: (params.DEPLOY_TO       ?: 'dev'),
  appVersion : (params.appVersion)
]

echo "Going to execute Jenkins shared library"
echo "ConfigMap: ${configMap}"

EKSDeploy(configMap)