# Commands Used – Cloud DFIR Lab

## Instance Metadata (IMDSv2)
curl -X PUT "http://169.254.169.254/latest/api/token" \
 -H "X-aws-ec2-metadata-token-ttl-seconds: 21600"

curl -H "X-aws-ec2-metadata-token: $TOKEN" \
 http://169.254.169.254/latest/meta-data/

---

## SSH Hardening
chmod 400 CloudDFIR.pem
ssh -i CloudDFIR.pem ec2-user@<public-ip>

---

## File System Analysis
mkdir ~/dfir_lab
chmod 700 ~/dfir_lab

openssl enc -d -aes-256-cbc -in testfile.enc -out recovered.txt -k "DummyPassword"

---

## Auditd Setup
sudo dnf install auditd -y
sudo systemctl enable --now auditd

---

## Audit Rules
sudo auditctl -w /home/ec2-user/dfir_lab/testfile.txt -p wa -k dfir_lab_test

---

## Log Review
sudo ausearch -k dfir_lab_test
sudo ausearch -k dfir_lab_test -i

---

## Cleanup
sudo auditctl -D