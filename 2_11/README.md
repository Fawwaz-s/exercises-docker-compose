                      ##CONTAINERIZED POSTGRES AND ADMINER
--WHAT IT DOES
I'm learning this course for a support engineer role, this is  minimal Docker Compose setup that runs 
PostgreSQL and adminer (a web-based database UI) in a container for local development.
This way no one needs to have Postgres installed or configured on their system.
This also helps with running psql code to connect with Postgres, adminer has a simple user interface to 
work with database.

--HOW IT WORKS
This is designed to reduce onboarding headaches, I included a healthcheck and used .env file to hide 
the credenttials, this is just my own personal choice to learn how to use this features
The container is live with simple lines : 
>> `cp .env.example .env`
>> `docker compose up`, 
>> `//localhost:8080` on local browser thats all!
>> `docker compose down` # to end container but keep data
>> `docker compose down -v` # to end container and delete data

FILES
>> compose.yaml #Our yaml file
>> .env & .env.example # the contents are identical, designed for you to set your own password and username.
>> .gitignore 



