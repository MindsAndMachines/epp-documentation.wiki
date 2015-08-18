| KEY                                         | LIMIT | FORMAT            | EXAMPLE        | REQUIRED | UNIQ |
| ---                                         | ---   | ---               | ---            | ---      | ---  |
| api_key                                     | 255   |                   |                | required |      |
| roid                                        | 255   | /\A[\w-]+\w+\z/   | "mm-1234"      | required | uniq |
| tld                                         | 255   | /\A\w+\z/         | "tld"          | required |      |
| domain                                      | 255   | /\A[\w-]+\.\w+\z/ | "domain.tld"   | required |      |
| registrar                                   | 6     |                   | "844"          | required |      |
| applicant.email                             | 255   | /\A[^@]+@[^@]+\z/ | "joe@test.com" | required |      |
| applicant.phone                             | 255   |                   |                |          |      |
| applicant.fax                               | 255   |                   |                |          |      |
| applicant.local_details.name                | 255   |                   |                |          |      |
| applicant.local_details.organisation        | 255   |                   |                |          |      |
| applicant.local_details.street_1            | 255   |                   |                |          |      |
| applicant.local_details.street_2            | 255   |                   |                |          |      |
| applicant.local_details.street_3            | 255   |                   |                |          |      |
| applicant.local_details.city                | 255   |                   |                |          |      |
| applicant.local_details.state               | 255   |                   |                |          |      |
| applicant.local_details.postcode            | 255   |                   |                |          |      |
| applicant.local_details.country             | 255   |                   |                |          |      |
| applicant.international_detail.name         | 255   |                   |                |          |      |
| applicant.international_detail.organisation | 255   |                   |                |          |      |
| applicant.international_detail.street_1     | 255   |                   |                |          |      |
| applicant.international_detail.street_2     | 255   |                   |                |          |      |
| applicant.international_detail.street_3     | 255   |                   |                |          |      |
| applicant.international_detail.city         | 255   |                   |                |          |      |
| applicant.international_detail.state        | 255   |                   |                |          |      |
| applicant.international_detail.postcode     | 255   |                   |                |          |      |
| applicant.international_detail.country      | 255   |                   |                |          |      |

