# React + Vite
 ## Installation and setup
 --> I used Vite to create this React+Tailwind Project using the command:  npm create vite@latest and I enterd my project name which is food-emoji
 --> After that I installed tailwindcss in food-emoji folder using the command: npm install tailwindcss @tailwindcss/vite
--> After this I updated vite.config.js with the code
plugins: [
  react(),
  tailwind(),
]
-->And after this index.css m tailwind ko import kr lia with the line @import "tailwindcss";
-->And then I cleaned the starter files like index.css, app.jsx and main.jsx, kyuki usme by default code ata h react ka

 ## Planning the UI Structure
--> Created different components Main Heading Emoji Search, Navbar, Footer, Search Bar, Meme Grid and Meme Cards

--> The folder structure is as follows
src/
  components/
    Navbar.jsx
    SearchBar.jsx
    MemeCard.jsx
  pages/
    Home.jsx
  App.jsx
  index.css


--> Iske baad I implemented navbar, usko pura meme grid ki length tk stretch kia
and search bar or baki components banaye

-->Iske baad api ka data fetch kia and home.jsx m useeffect hook use kia
 and uske baad search functionality implement kri
-->Iske baad meme cards ka UI implement kia and then hr component ko Home m assemble kia