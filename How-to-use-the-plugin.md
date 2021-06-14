## User Registration 

1. Endpoint **https://admin.lighthousechurch.in/wp-json/inpursuit/v1/register**
> **Headers required**
1. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. username
2. password 
3. email
#### `NOTE: All parameters are required` 
***


## How to create application password ?

1. Endpoint
**https://admin.lighthousechurch.in/wp-admin/admin-ajax.php?action=auth_with_flutter&ukey=your_base64encoded_username&pkey=your_base64encoded_password**
2. Response will contain a key called _**new_password**_ . Save its value
3. Now, in order to make any http requests use **_your_username_** and _**new_password**_ **`( generated using the application password )`** for **authorization**

***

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