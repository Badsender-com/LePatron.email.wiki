## Glossary

### App

LePatron application is made of two parts

- [The editor](#the-editor)
- [The dashboard](#the-dashboard)

#### The editor

The editor is, at first, an updated fork of Mosaico. It allow the user to edit mails based on templates, and send or export the generated mails.

#### The dashboard

The dashboard is the interface that allow you to navigate between groups / mails, and allow you to configure their behavior.

### User Roles

There are 3 main roles inside the LePatron app, which are:

- **[Administrator](#administrator)**
- **[Group admin](#group-admin)**
- **[User](#user)**

#### Administrator

The administrator can do:
- Create groups
- Create new users
- Add group admin

#### Group admin

The group admin have access only to the group he was given the access. He can do:
- Add users
- Create folders
- Import emails templates
- Configure FTP access
- [Configure ESP connectors](https://github.com/Badsender-com/LePatron.email/wiki/ESP)

#### User

The user have only access to the group where he was added. He can do:
- Update emails from the editor