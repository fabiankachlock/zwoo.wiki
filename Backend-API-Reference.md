Everything related to backend class parameters and method

Namespaces:
- [Authentication](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#authentication)

Classes:
- [Queue](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#queue)

## Queue

# Authentication

## List of Classes

- [Email](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#email)
- [SMTPClass](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#smtpclass)

## Email
### Properties

type        | name
------------|------------------------
std::string | from
std::string | to
std::string | subject
std::string | header
std::vector<<std::string>> | message

### Methods

return type| method name
-----------|---------------------------------------------------------
void       | AddLine(std::string line)

### Property Description
#### from
> Email of the Sender

#### to
> Email to send Email to

#### subject
> Subject of the Email

#### header
> Header of the Email

#### message 
> Message to Send

### Methods Description
####  AddLine(std::string line)
> Adds a Line to the message

## SMTPClass
### Properties

type        | name
------------|------------------------
std::string | m_username
std::string | m_password

### Methods

return type| method name
-----------|---------------------------------------------------------
int        | SendEmail(Email email)

### Property Description
#### m_username
> Gmail Username

#### m_password
> Gmail Password

### Methods Description
####  SendEmail(Email email)
> Send Email over gmail SMTP Server