[[images/alexandria.png]]
Alexandria
========
<a href="http://www.alexability.com">http://www.alexability.com</a>

<a href="{ sandbox_website }">Public Sandbox Description</a>

{ description }

## <a href="mailto:info@fintechsandbox.org?subject=Request introduction to { name }&Body=FinTech Sandbox%2c%0d    Could you please introduce my firm to { name }?%0dWe are interested in learning more.%0d%0dThank you">Click here to be introduced to { name }</a> ##

### Information

| Contact | Details |
| :-- | :-- |
| <a href="mailto:{ email }"><img src="images/icons/email.png" width="50px"></img>{ email }</a> | <a href="{ linkedin }"><img src="images/icons/linkedin.png" width="50px"></img>{ linkedin }</a> |
| <a href="tel:{ phone }"><img src="images/icons/phone.png" width="50px"></img>{ phone }</a>    | <a href="{ crunchbase }"><img src="images/icons/crunchbase.jpg" width="50px"></img>{ crunchbase }</a> |
| | <a href="{ google-plus }"><img src="images/icons/google-plus.png" width="50px"></img>{ google-plus }</a> |

| Social Media |
| --- |
| <a href="{ twitter }"><img src="images/icons/twitter.png" width="50px"></img>{ twitter }</a> |
| <a href="{ instagram }"><img src="images/icons/instagram.png" width="50px"></img>{ instagram }</a> |
| <a href="{ facebook }"><img src="images/icons/facebook.png" width="50px"></img>{ facebook }</a> |


## Sandbox Member:
* Data Provider Since: { provider_start_date }

### Contact Information

| Profile | Name | Role | Email Address | LinkedIn | Twitter | Slack | Skills |
|---------|------|------|---------------|----------|---------|-------|--------|
| <img src="{ person1_image }" width="50px"> | { person1_name } | { person1_role } | { person1_email } | { person1_linkedin } | { person1_twitter } | { person1_slack } | { person1_skills } |

# Products #
Below is a list of Products offered by this data provider.

### Sample Product ###
{ product1_description }

**Business Model Specs:**
* Cost or Licensing Structures: { product1_costs }

**Technical Specs:**
 * Delivery Method: { product1_delivery_method }
 * Update Frequency: { product1_update_frequency }

**Marketing Materials** (list of pdfs or files that have been uploaded to the wiki)
 * { product1_marketing_doc_1 }
 * { product1_marketing_doc_2 }

 **Technical Documents** (list of pdfs or files that have been uploaded to the wiki)
  * { product1_technical_doc_1 }
  * { product1_technical_doc_2 }

# Reviews #

### { review1_sandbox_member }: { review1_date } ###
{ review1_text }

### { review2_sandbox_member }: { review2_date } ###
{ review2_text }

# OLD README.md #
# Elsen's Experience
Alexandria uses the content and context of news stories to analyze the information in real time and provide a sentiment analysis. Using probabilistic algorithms developed from a concept-based, non-linear statistical methodology of testing finance professionals, Alexandria has the ability to model complex dependencies between various words of semantic information, which helps it better identify sentiment than standard rules-based approaches. Sentiment data over a certain period is aggregated into a log net sentiment metric, which can then be compared with other companies in the market. Alexandria prefers to deliver their data in CSV format over FTP.

Elsen used Alexandria's market sentiment analysis data set to perform a series of client-tailored backtests. Data was delivered through flat files.

## ingest_alexandria.py
Quick script using psycopg2 to parse and write alexandria files to postgresql tables.
