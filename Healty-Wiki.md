## Deployment Link

[Heroku Link](https://healthy-main-qmadvtmipkdvvsz6k.herokuapp.com)

## Postman APIS

## Create user

```curl --location --request POST 'http://127.0.0.1:8080/createuser' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "test2",
    "password": "testing"
}'

```

## Login user

```curl --location --request POST 'http://127.0.0.1:8080/loginuser' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "test2",
    "password": "testing"
}'

```

## Create Habit

```
curl --location --request POST 'http://127.0.0.1:8080/createhabit' \
--header 'Content-Type: application/json' \
--data-raw '{
    "userId": "5face94d05d2634ff729415d",
    "name": "testhabit22",
    "frequency": "weekly",
    "startDate": "2020-10-19",
    "endDate": "2021-10-30",
    "hour": 3
}'

```

## Mark activity as done

```

curl --location --request GET 'http://localhost:8080/markdone?name=testhabit22&date=2021-03-08'

```

## Get All the activity based on user id

```

curl --location --request GET 'http://127.0.0.1:8080/getuserhabit?userid=5face94d05d2634ff729415d'

```

## Database

```
MongoDB

```

## Collection Name

```
user // contains the details of username and password
habit // contains the details of the habits of every user being created 
```

## Web Pages

```
index.html // can perform login and signup
user.html // displays user's total stars collected along with win streaks left. Displays the name of the created habit along with the dates of recursion.
```

## Project Structure (Packages)

```
Constants // contains all the constants to be required by the application
Controller // Contains all the controllers defined in the application to perform all the crud operations
Objects // Contains all the objects defined within the project structure
Services // Services folder contains all the independent and dependent services defined and required by the application
Validation // Used to perform validations on the user input to the controllers
```
