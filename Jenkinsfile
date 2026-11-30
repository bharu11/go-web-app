pipeline {
	agent any
	environment {
		IMAGE = "bharu11/go-web-app"
		TAG = "${BUILD_NUMBER}"
		PATH  = "/snap/bin:${env.PATH}"
}
	stages {
		stage ("build and test") {
			steps {
				sh "go build -o main ."
				sh " go test ./..."
}
}
stage ("image build") {
                        steps {
			withCredentials([usernamePassword(credentialsId: 'dockercreds', usernameVariable: "DH_USER", passwordVariable: "DH_TOKEN")]) {
				sh 'echo "$DH_TOKEN" | docker login -u "${DH_USER}" --password-stdin'
                                sh 'docker build -t ${IMAGE}:${BUILD_NUMBER} .'
				sh 'docker push ${IMAGE}:${BUILD_NUMBER}'
}}
}
stage ("update helm tag") {
                        steps {
                        withCredentials([usernamePassword(credentialsId: 'githubcreds', usernameVariable: "GIT_USER", passwordVariable: "GIT_TOKEN")]) {
                                sh '''
					set -e
					sed -i "s/^  tag:.*/  tag: '$TAG'/" helm/go-web-app-chart/values.yaml
					git add helm/go-web-app-chart/values.yaml
					git -c user.name=jenkins -c user.email=jenkins@localhost commit -m "upadte image tag $TAG"
					git push https://$GIT_USER:$GIT_TOKEN@github.com/bharu11/go-web-app.git HEAD:main
				'''
}
}
       
}
}
}
