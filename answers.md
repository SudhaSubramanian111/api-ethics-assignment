
#Task 1 — Classify and Handle PII Fields

full_name - Direct PII
email  - Direct PII
date_of_birth - Direct PII
zip_code - Indirect PII
job_title - Direct PII
diagnosis_notes - Direct PII

Classify each field as either Direct PII or Indirect PII.
For each field, state whether you would drop it, mask it, or pseudonymize it before sharing, and briefly justify your choice.

full_name - pseudonymize
email  - mask it
date_of_birth - Mask
zip_code - drop it
job_title - mask
diagnosis_notes - pseudonymize

#Task 2 — Audit the API Script for Ethical Compliance

```import requests
import time

API_URL = "https://healthstats-api.example.com/records"
API_KEY =  getenv('API_KEY')  

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    time.sleep(1)

# Store all records permanently in company database
save_to_database(records)```

page - It will be based on the Rate Limit applied in the TOS.For eg: Single request per seconds. Need to sleep for 1m.

API_KEY - It should be sent as masked.Never hardcode this.Either handle it in the environment variable/KeyVault to store it