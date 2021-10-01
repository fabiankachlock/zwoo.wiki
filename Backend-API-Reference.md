Everything related to backend class parameters and method

Namespaces:
- [Authentication](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#authentication)

Classes:
- [Queue](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#queue)

## Queue
**#include "utils/Queue.h"**

Simple Multithread Queue Implementation
T is the class the Queue should queue

### Methods

return type      | method name
-----------------|-------------------------------
std::optional<T> | pop()
std::optional<T> | peek()
std::optional<T> | push(const T &item)

### Methods Description
####  pop()
> pops (returns and deletes) the first element of the queue or if no element is available returns nothing 

####  peek()
> peeks the first element of the queue or if no element is available returns nothing

####  push(const T &item)
> pushes item at the end of the queue

# Authentication

## List of Classes

- [Email](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#email)
- [SMTPClass](https://github.com/fabiankachlock/zwoo/wiki/Backend-API-Reference#smtpclass)

## Email
**#include "Authentication/SMTPClient.h**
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
**#include "Authentication/SMTPClient.h**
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