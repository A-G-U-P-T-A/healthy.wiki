### Running Link

[Heroku Link](https://healthy-main-qmadvtmipkdvvsz6k.herokuapp.com)

### Postman APIS

Create user

`curl --location --request POST 'http://127.0.0.1:8080/createuser' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "test2",
    "password": "testing"
}'`

Login user

`curl --location --request POST 'http://127.0.0.1:8080/loginuser' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "test2",
    "password": "testing"
}'`

Create Habit

`curl --location --request POST 'http://127.0.0.1:8080/createhabit' \
--header 'Content-Type: application/json' \
--data-raw '{
    "userId": "5face94d05d2634ff729415d",
    "name": "testhabit22",
    "frequency": "weekly",
    "startDate": "2020-10-19",
    "endDate": "2021-10-30",
    "hour": 3
}'`