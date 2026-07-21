# multi-env-deploy
Create a manual GitHub Actions workflow that allows a user to choose the deployment environment at runtime. 
In real-world CI/CD pipelines, deployments are often executed manually and target specific environments such as development, staging, or production. This prevents accidental production deployments and gives teams better control over release workflows.
The workflow will accept user input through the GitHub UI and execute deployment logic based on the selected environment.
