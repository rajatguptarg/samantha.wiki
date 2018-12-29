# Zeus Agent

This tool is an agent which sends logs to Zeus.


## Architecture


Log Line -> Goes to Celery -> Celery sends it to RabbitMQ -> Gets acknowledgement -> Keep Stats