Building React Applications with Different Frameworks

Next.js

used command
"npx create-next-app@latest your-next-app"
to kick things off.

- created a visually appealing UI via the app/page.tsx file

used npm run dev to start server then went to localhost:3000

Remix 

used command 
"npx create-remix your-remix-app"
to begin.

created a folder for blog posts

created a post called hello-world.md

installed front-matter "npm install front-matter" in order to treat Markdown as a data source

created a loader utility to read files in post.server.ts

created a new route file at rotes/blog._index.tsx

Created a parent layout at routes/blog.tsx

Setup individual post route in routes/blog.$slug.tsx

Markdown source is the local filesystem database

Loaders run on the server so html is ready before it hits the browser

UI is nested via blog.tsx and Outlet 


Ran into version issues with remix which was rather offputting. 