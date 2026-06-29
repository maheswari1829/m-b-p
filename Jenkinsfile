pipeline {
  agent any
  stages {
      stage ('code') {
	      steps {
		    echo 'getting code  from github'
		  }
	  }
	  stage ('build') {
	      steps {
		    echo 'buidling the apllication'
		  }
	  }
      stage ('artifact') {
	      steps {
		      echo 'store artifacts'
		  }
	  }
	  stage ('deploy') {
	      steps {
		     echo 'deploying application'
		  }
	  }
	  stage ('sonarqube') {
          steps {
             echo 'code quality analysis'
          }
      }
  }
}  
EOF 
