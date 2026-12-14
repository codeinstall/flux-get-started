Run the following from the repository root.
git grep -inE 'dbbackup|db_backup|db-backup' -- terraform/environments/ccms-ebs


git grep -inE 'cloudwatch_metric_alarm|sns_topic|chatbot|slack|lambda_function|scheduler_schedule' -- terraform/environments/ccms-ebs


From the relevant AWS account:
aws sts get-caller-identity


aws s3api list-buckets \
  --query "Buckets[?contains(Name, 'dbbackup')].Name" \
  --output table



git checkout -b feat/SRE-283-dbbackup-monitoring
