Welcome to the IAC_terraform wiki!
It is similar to [AWS Cloud Formation](https://www.simplilearn.com/tutorials/aws-tutorial/aws-cloudformation) in the sense that it is also an “infrastructure as code” tool that allows you to create, update, and version your AWS infrastructure.

IAC or Infrastructure as Code](https://www.simplilearn.com/what-is-infrastructure-as-code-article) allows you to build, change, and manage your infrastructure through coding instead of manual processes

terraform init - initializes the current directory
terraform refresh - refreshes the state file
terraform output - views Terraform outputs
terraform apply - applies the Terraform code and builds stuff
terraform destroy - destroys what has been built by Terraform
terraform graph - creates a DOT-formatted graph
terraform plan - a dry run to see what Terraform will do


### Terraform backend :
Each Terraform configuration can specify a backend, which defines two main things:

### Where operations are performed 
Where the state is stored (Terraform keeps track of all the resources created in a state file)


### What are modules in Terraform?

A jug for numerous resources that are used jointly is known as a module in Terraform. The root module includes resources mentioned in the .tf files and is required for every Terraform.

### Explain State File Locking?

State file locking is Terraform mechanism in which operations on a specific state file are blocked to avoid conflicts between multiple users performing the same process. When one user releases the lock, then only the other one can operate on that state. This helps in preventing state file corruption. This is a backend operation.



