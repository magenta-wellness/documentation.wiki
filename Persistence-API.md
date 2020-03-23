[Amazon SQS Messenger Transport Broker](https://www.linkedin.com/pulse/how-use-amazon-sqs-symfony-4-siar%C5%BEuk-piatro%C5%ADski/)

## Dependencies
- Doctrine
- Enqueue
- [enqueue/sqs](https://github.com/php-enqueue/sqs) Message Queue Amazon SQS Transport
### enqueue/sqs
`composer require enqueue/sqs`
> Using Amazon SQS in Enqueue                             
>   * Configure ENQUEUE_DSN=sqs:?key=aKey&secret=aSecret&region=aRegion
>     in your .env file.
>   * For the full options, see
>     https://github.com/php-enqueue/enqueue-dev/blob/master/docs/transport/sqs.md

Sample WorkerRequest Json

`
{
"type": "INVOICE", 
"action": "CREATE",
"uuid": "UNIQUE_ID_026",
	"payload" : {
		"type": "BENEFIT_PROVIDER", 

		"number": "CLIENT-123-200301-200313-BCP-5988",
		"entries":[
			{"redemptionCode":"RMPT-0001-0006-08X3-2809-2017"},
			{}
		],
		"title":"Hello World!",
		"body":"This is my first post!",
		"fromTime": {
        "date": "2020-03-12 04:34:04.292594",
        "timezone_type": 3,
        "timezone": "UTC"
    },
    "toTime": {
        "date": "2020-03-15 04:34:04.292594",
        "timezone_type": 3,
        "timezone": "UTC"
    }
	}
}
`