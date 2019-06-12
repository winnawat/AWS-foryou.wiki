# AWS-foryou
### AWS-foryou helps you decide which AWS instance to use for your machine learning project. Input your algorithm, dataset, and your choice of constraints, be it time or budget, and AWS-foryou will help you decide which instance best suits your needs.
---
# Motivation
### There are tens of thousands of possible instances on Amazon Web Services and it can be difficult deciding which one to choose.  AWS-foryou would help a potential AWS user choose the best instance for a given project.
---
# Use Cases
### There are three general use cases, the first use case is where a user wants to complete their project as fast as possible and is willing to pay more to accomplish this. The second use case is where a user wants to complete a project for the least cost possible.
---
# How does AWS-foryou work?
### AWS-foryou works by running a benchmark algorithm on the MNIST handwriting images dataset on both the users machine and AWS instances.  This gives a performance differential between the users machine and the AWS instances.  Then next step is to run the users algorithm on small percentages of the users dataset, this is done three times and average times are recorded.  AWS-foryou then uses these times to fit this data to four performance curves(linear, n-squared, log(n) and nlog(n)) and then optimizes each of these functions. The best fit function(smallest residuals) is selected and then used to compute an estimate of the time required to run the users algorithm on the users entire data set on the users machine.  The performance differential from benchmarking is then used to estimate time required on each AWS instance.  AWS-foryou then queries Amazon to get pricing for each of the AWS instances.  Total cost is a product of estimated time on the AWS instance and the hourly cost of the instance.  The final output of AWS-foryou is a table with AWS instances, times and costs.  The user can then sort the table to find the instance which best meets their needs.
---
# How to Use AWS-foryou?
### To use AWS-foryou a person would pip install the package, run "aws_foryou.aws-foryou" which would run a benchmark algorithm on the users machine as well as running the users algorithm on small portions of the users dataset.  AWS-for you would then return a table of instances, projected time to completions and cost.  The user would then sort this table to find the instance that best fits their criteria.
---
# Examples
### See the [example jupyter notebook](https://github.com/winnawat/AWS-foryou/blob/master/examples/examples.ipynb)
