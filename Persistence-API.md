[Amazon SQS Messenger Transport Broker](https://www.linkedin.com/pulse/how-use-amazon-sqs-symfony-4-siar%C5%BEuk-piatro%C5%ADski/)

## Dependencies
- Doctrine
- Enqueue
- [enqueue/sqs](https://github.com/php-enqueue/sqs) Message Queue Amazon SQS Transport
### enqueue/sqs
`composer require enqueue/sqs                             `
 `Using Amazon SQS in Enqueue                             `
  `* Configure **ENQUEUE_DSN=sqs:?key=aKey&secret=aSecret&region=aRegion**`
    `in your .env file.`
  `* For the full options, see`
    `https://github.com/php-enqueue/enqueue-dev/blob/master/docs/transport/sqs.md`