# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. After the second incident, paste `aws s3api list-object-versions` for both files. What is a delete marker and why does a deleted file still exist?

the delete marker marks the file as deleted its the newest version of the file. the file itself is still there for versioning and when you delete the marker, the file gets available again

**Your answer:**
{
    "Versions": [
        {
            "ETag": "\"d3093f9b9e17c9fda32ee37de43f1c4c\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 21,
            "StorageClass": "STANDARD",
            "Key": "customers.csv",
            "VersionId": "OIXM5JN8Th5OehG6fC72MVNuzaCgYJ3z",
            "IsLatest": false,
            "LastModified": "2026-12-13T16:19:46+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"559df151de35a1105167ddd64cf8bd5e\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 24,
            "StorageClass": "STANDARD",
            "Key": "reports/2026-10.csv",
            "VersionId": "BjkcQ4v3bpDkfw_2ASgbLxC3oAR6LDuT",
            "IsLatest": true,
            "LastModified": "2026-12-13T16:20:30+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"ff76864875b9cb73f98f37e45809d882\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 33,
            "StorageClass": "STANDARD",
            "Key": "reports/2026-10.csv",
            "VersionId": "AIl2_.3GbUEWyTHgAUGzSxj_YtVgqHLW",
            "IsLatest": false,
            "LastModified": "2026-12-13T16:19:44+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"559df151de35a1105167ddd64cf8bd5e\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 24,
            "StorageClass": "STANDARD",
            "Key": "reports/2026-10.csv",
            "VersionId": "null",
            "IsLatest": false,
            "LastModified": "2026-12-13T16:18:26+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        }
    ],
    "DeleteMarkers": [
        {
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            },
            "Key": "customers.csv",
            "VersionId": "TbmRCA93wPw5k1xB2A679dMjzUT1iOzi",
            "IsLatest": true,
            "LastModified": "2026-12-13T16:20:31+00:00"
        }
    ],
    "RequestCharged": null,
    "Prefix": ""
}

### Q2. Show the exact commands that restored the report and the customer list. Why restore by copying the old version to the current key instead of deleting the newest version?

**Your answer:**

daniel@thinkpad:~/lab1/devops-lab-aws-s3-versioning$ aws s3api copy-object --bucket $B --key reports/2026-10.csv \
  --copy-source "$B/reports/2026-10.csv?versionId=AIl2_.3GbUEWyTHgAUGzSxj_YtVgqHLW"


so that the history reflects what happened. if we delete the file, we delete evidence

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

daniel@thinkpad:~/lab1/devops-lab-aws-s3-versioning$ ./verify.sh
PASS  no AWS keys in the repository
== The bucket ==
PASS  the bucket clippy-reports-daniel-686699774218 exists
PASS  versioning is Enabled
PASS  all four public access block options are on
PASS  default encryption is on
PASS  lifecycle: old (noncurrent) versions expire after 30 to 365 days
PASS  lifecycle: incomplete multipart uploads are aborted within 7 days
PASS  the bucket is tagged lab=aws-s3-versioning
== The recovery ==
PASS  reports/2026-10.csv holds the ORIGINAL report again
PASS  customers.csv exists again with the original content
PASS  the report has at least 3 versions (original, garbage, restored), so you recovered with versioning ON
PASS  the garbage version is still in the history (you did not erase the evidence)

ALL CHECKS PASSED (12/12)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

daniel@thinkpad:~/lab1/devops-lab-aws-s3-versioning$ ./verify-teardown.sh
Checking account 686699774218 (handle daniel)
PASS  the bucket clippy-reports-daniel-686699774218 is gone
PASS  no bucket of yours named clippy-reports-daniel-*

TEARDOWN VERIFIED (2/2) in account 686699774218
daniel@thinkpad:~/lab1/devops-lab-aws-s3-versioning$