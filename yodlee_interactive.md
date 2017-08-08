[[images/yodlee_interactive.png]]
Yodlee Interactive
========
<a href="http://interactive.yodlee.com/">http://interactive.yodlee.com/</a>

<a href="http://fintechsandbox.org/partner/yodlee-interactive">Public Sandbox Description</a>


## About Yodlee

Yodlee® (NASDAQ: YDLE) is a leading technology and applications platform powering dynamic, cloud-based innovation for digital financial services. More than 750 companies in over 16 countries, including 9 of the 15 largest U.S. banks and hundreds of Internet services companies, subscribe to the Yodlee platform to power personalized financial apps and services for millions of consumers. Yodlee solutions help transform the speed and delivery of financial innovation, improve digital customer experiences, and deepen customer engagement.

## About Yodlee Interactive

Yodlee Interactive is focused on making the Yodlee platform available everywhere that value can be created by entrepreneurs, partners, and developers to build digital financial apps and services. As the architects of a new digital ecosystem, Yodlee Interactive optimizes the wisdom of the financial technology crowd to create, catalyze, and distribute innovations faster through an open and secure data API. Used by hundreds of companies, both small and large, Yodlee Interactive is the horsepower behind today’s coolest and most personalized digital experiences. 

## <a href="mailto:info@fintechsandbox.org?subject=Request introduction to Yodlee Interactive&Body=FinTech Sandbox%2c%0d    Could you please introduce my firm to Yodlee Interactive?%0dWe are interested in learning more.%0d%0dThank you">Click here to be introduced to Yodlee Interactive</a> ##

### Information

| Contact | Details |
| :-- | :-- |
| <a href="mailto:fintechsandbox@yodlee.com"><img src="images/icons/email.png" width="50px"></img>fintechsandbox@yodlee.com</a> | <a href="https://www.linkedin.com/company/yodlee-interactive"><img src="images/icons/linkedin.png" width="50px"></img>https://www.linkedin.com/company/yodlee-interactive</a> |
| <a href="tel:{ phone }"><img src="images/icons/phone.png" width="50px"></img>{ phone }</a>    | <a href="{ crunchbase }"><img src="images/icons/crunchbase.jpg" width="50px"></img>{ crunchbase }</a> |
| | <a href="{ google-plus }"><img src="images/icons/google-plus.png" width="50px"></img>{ google-plus }</a> |

| Social Media |
| --- |
| <a href="https://twitter.com/YIDeveloper"><img src="images/icons/twitter.png" width="50px"></img>https://twitter.com/YIDeveloper</a> |
| <a href="{ instagram }"><img src="images/icons/instagram.png" width="50px"></img>{ instagram }</a> |
| <a href="{ facebook }"><img src="images/icons/facebook.png" width="50px"></img>{ facebook }</a> |


## Sandbox Member:
* Data Provider Since: { provider_start_date }

### Contact Information

| Profile | Name | Role | Email Address | LinkedIn | Twitter | Slack | Skills |
|---------|------|------|---------------|----------|---------|-------|--------|
| <img src="{ person1_image }" width="50px"> | { person1_name } | { person1_role } | { person1_email } | { person1_linkedin } | { person1_twitter } | { person1_slack } | { person1_skills } |

# Available products #

## Aggregation API
Yodlee Interactive Aggregation API is designed for clients who need permission-based access and bank-level security to access their customers’ bank, credit card, investment, and loan accounts.

http://interactive.yodlee.com/products/aggregation-api

## IAV API
With the Instant Account Verification API, clients can confirm the ownership of the account, verify the owner’s identity and the account balance and more. Today, Yodlee verifies more than 35,000 accounts each day, enabling fast digital transactions while reducing your risk.

http://interactive.yodlee.com/products/iav-api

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

## AlphaPack initial yodlee

We're using Yodlee Interactive's Aggregation API. It comes in both SOAP and REST API formats. We use REST. See their [REST Quick Start Guide](https://developer.yodlee.com/Aggregation_API/Aggregation_Quickstart/Aggregation_REST_Quick_Start_Guide).

I'd suggest signing up for a free 3month Yodlee trial, this is their "Sandbox" environment. Do not confuse this with the product being offered through FinTech Sandbox. This is particularly useful because of it gives you access to the
'TestDrive' GUI. This allows you to access all their API functions and visually examine the data returned before writing code. See [https://developer.yodlee.com/TestDrive](https://developer.yodlee.com/TestDrive).

Yodlee is different from market-data datasets in that there isn't necessarily a limit to the data you can retrieve. It is only limited by the actual accounts that a user has.

For the data we receive via the aggregation API we're parsing out information for each of our clients' accounts
eg: credit cards, checking, brokerage
Full list and a high-level description of the data model: [https://developer.yodlee.com/Aggregation_API/Aggregation_Services_Guide/Data_Model](https://developer.yodlee.com/Aggregation_API/Aggregation_Services_Guide/Data_Model)

General tips: It's important to remember that Yodlee is screen-scraping custodian sites. They can normalize as much they can but at the end of the day they do not guarantee that all the data will be normalized

Fastlink is their offering to generate an iframe on your site so you don't have to build anything while you are testing out the
data in [sample code](https://developer.yodlee.com/Aggregation_API/Aggregation_Services_Guide/FastLink_for_Aggregation).
