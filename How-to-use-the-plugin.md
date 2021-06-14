## How to add a new member ?

1. Endpoint **https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-members**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title: member_name
2. status: publish[by default its draft]
3. gender
4. group
5. profession
6. member_status
7. location
8. email
9. phone 

> **Now simply POST THE REQUEST**

***

## How to add a new event ?

1. Endpoint **https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-events**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title: event_name
2. status: publish[by default its draft]
3. event_type
7. location

> **Now simply POST THE REQUEST**

***