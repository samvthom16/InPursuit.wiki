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

## Secure Login with OTP
1. Endpoint to generate otp **https://admin.lighthousechurch.in/wp-json/inpursuit/v1/verify/**

> **Headers required**
1. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. email_address: _**base64encoded(email_address)**_
2. email_otp: _**base64encoded(email_otp)**_

> **Now simply send POST REQUEST**

***

2. Endpoint for receiving user data along with application password **https://admin.lighthousechurch.in/wp-json/inpursuit/v1/authentication/**
> **Headers required**
1. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. email_address: _**base64encoded(email_address)**_

#### `NOTE: All parameters are required` 

> **Now simply send POST REQUEST**

***

## How to upload image ?
1. Endpoint **https://admin.lighthousechurch.in/wp-json/wp/v2/media/**
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_
2. Content-Disposition: attachment; filename="filename.jpeg" **`(Allowed Image types: .jpg, .jpeg, .png, .gif, .ico)`**
> **Body Parameters**
1. file: _**file_path**_

> **Now simply send POST REQUEST**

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
10. special_events[birthday]: YYYY-MM-DD
11. special_events[wedding]: YYYY-MM-DD
12. featured_media: uploaded_image_id

> **Now simply send POST REQUEST**

***

## How to update member attendance ?
1. Endpoint Get single member **https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-members/member_id**
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. event_id
2. attended: 0/1

#### `NOTE: ` 
1. All parameters are required
2. attended field will be updated only if the event_id is provided

> **Now simply send POST REQUEST**

***

## How to create a new comment ?

1. Endpoint **https://admin.lighthousechurch.in/wp-json/inpursuit/v1/comments**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. comment
2. post: member_id

> **Now simply send POST REQUEST**

***

## How to get member history ?

1. Endpoint **https://admin.lighthousechurch.in/wp-json/inpursuit/v1/history/member_id**
#### `NOTE: In order to get specific history-type check for **type** in the response` 

`Available Types: event, comment`

***

## How to add a new event ?

1. Endpoint **https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-events**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title: event_name
2. status: publish[by default its draft]
3. inpursuit-event-type
4. location
5. featured_media: uploaded_image_id

> **Now simply send POST REQUEST**

***
### Settings Endpoint :

**https://admin.lighthousechurch.in/wp-json/inpursuit/v1/settings**

***

### Users Endpoint:
1. Get single member **https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-members/member_id**

***

### Pagination Endpoint :

#### For Members
**https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-members/?page=page_number&per_page=total_posts_per_page**

#### For Events
**https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-events/?page=page_number&per_page=total_posts_per_page**

#### For Comments
**https://admin.lighthousechurch.in/wp-json/inpursuit/v1/comments/?page=page_number&per_page=total_posts_per_page**

#### `NOTE:`
1. **page**     : Current page number
2. **per_page** : Total number of records to return in one request, specified as an integer from 1 to 100.

**Reference : https://developer.wordpress.org/rest-api/using-the-rest-api/pagination/#pagination-parameters**
