# ShutterSpace

A skill-sharing platform for photographers, with photo challenges, posts, learning plans and progress updates. Built as a team project.

**Built with:** Java, Spring Boot, Spring Data JPA, MySQL, React, Vite, Tailwind CSS

## My part

I built the learning plan feature across the backend and frontend, including file uploads for learning resources. I also added the user service and the signup page.

## Structure

Each feature has its own Spring Boot service and React frontend:

| Feature | Backend | Frontend |
|---|---|---|
| Learning plans | `backend/learning-plan-backend` | `frontend/lp-frontend` |
| Users | `backend/user-service` | `frontend/user-frontend` |
| Posts | `backend/pms-backend` | `frontend/pms-frontend` |
| Challenges | `backend/create_challenge` | `frontend/create_challenge` |
| Challenge entries | `backend/user_create_challenge` | `frontend/user_create_challenge` |
| Progress updates | `skill-sharing/skill-sharing-app/backend` | `skill-sharing/skill-sharing-app/frontend` |

## Run a feature

You need Java, Maven, Node.js and MySQL.

1. Set your own MySQL username and password in that service's `application.properties`.
2. In the backend folder, run `mvn spring-boot:run`.
3. In the frontend folder, run `npm install`. Then run `npm run dev`, or `npm start` for the two challenge frontends.

The `user-service` folder contains the source code but not its `pom.xml`, so it needs one before it will build.

## Team

Built with Hamooth Ahamed, Aakif-byte and kau-z.
