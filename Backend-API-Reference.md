# Authentication

## List of Classes

- [Email]()
- [SMTPClass]()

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