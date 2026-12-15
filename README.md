# DAY ONE
This is Day one for my authentication and authorization project which is acting as my initial project to 
introduce me to backend web development. i will be writing all the documentation here in this readme file about
my findings, research, challenges and also break throughs through out this journey of backend.

The tasks for day one where very simple:
- Creating Github repository called authentication and authorization
- Installed Express5 in my VS code workspace and also created 2 files in it i.e .gitignore and .env
- Then i configured the ES modules and created my first commit "day one" and pushed the project files.

In the coming days, i will be describing what this project is all about but it summary the main target is to
acquire the knowledge and practical skills required to design, implement, test and maintain a secure
authentication and authorization REST API. Alright, that was day one. no challenges yet no research since this
was basic knowledge so see you on day 2.

# DAY TWO
This is Day two, and it was all about databases, since i chose postgresql and prisma as my ORM, Today i was
able to complete day two's simple tasks which were:

- Start postgres server on my computer(it was already installed).
- I also created a database called auth_api and was able to connect it to my project locally via localhost
setup (details are in the env.example file).
- And yes, i placed the connection settings in the .env and its not commited with other files since
it has my database password, though for follow up purposes, i created the .env.example file which has the same setup minus my db_secrets(password) so anyone is free to add their own.

Some of the challenges i met were:
- I wasn't familiar with many postgres commands like \l, \du, \c etc..
- Ran into a merge conflict on my second commit, since i had a README file on my github repo, yet it was not in my local workspace, so i did a git pull and merge, then later pushed the changes.

At the end of it all my final task was to document my database configuration and setup, so here is how everything was set:

## Database Configuration

This project uses PostgreSQL as its relational
database management system.

### Local Database Settings

- Database: auth_api
- Host: localhost
- Port: 5432
- Database User: auth_api_user

### Environment Setup

1. Create a local PostgreSQL database named auth_api.
2. Create a database role named auth_api_user.
3. Copy .env.example into a new .env file.
4. Configure your local database credentials.
5. Never commit your .env file.

### Database Connection

The application connects to PostgreSQL
using environment variables.

See .env.example for the required configuration.

Alright, that's it all for the day 2, we meet again tomorrow for day 3.

