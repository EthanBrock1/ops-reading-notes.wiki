# ***Ops 401 Reading 16***

# Reading
## Lessons Learned from the Capital One Data Breach (PDF)

### 1. What were the three commands used for the attack?
    - {
AccessKeyId: "<access key>",
SecretAccessKey: "<secret key>",
}
    - $ aws s3 ls
    - $ aws s3 sync s3://somebucket
### 2. What misconfiguration of AWS components allowed the attacker to access sensitive data?
    - WAF
### 3. What are two of the AWS Governance practices that could have prevented such attack?
    - 1. 	 Review all access paths and permissions from human identities or non-human identities (e.g., ec2
	 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management 		
	 (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data.
    - 2. 	 AWS lists a few basics here https://aws.amazon.com/premiumsupport/knowledge-center/secure-	
	 s3-resources/. Zscaler Workload Posture with Cloud Security Posture Management (CSPM) 	 	
	 automates 100’s of these policies. It provides security and compliance views across all AWS, 	 	
	 including verification of the use of version 2 of the EC2 Metadata service instead of version 1 that
	 would have prevented the compromise of the credentials.

### Things I want to know more about.