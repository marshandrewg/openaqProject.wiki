Using React for front end. I've had a bit of experience using it in a previous project: FoodZar, but the requirements of that project ended up being overwhelming (Google Maps Integration, YelpFusion API integration) during a difficult semester. So this would be a perfect simple project to use it with, as I've used Node and NPM before to manage other dependencies as well so using React is a natural extension to that. (Plus I used fetch in the FoodZar project and know how to do basic REST API calls through that in React)

For developing the project: Making a basic outline is very easy with React as there is a single page site option, I realize the majority of my time will probably be spent figuring out how to data-load (Ideally I want the user to have a dropdown to select a country/city, but to do that I will have to account for the fact the fetch is performed asynchronously and figure out how to handle that in React in an aesthetically pleasing way.

After some basic research I came across an [article](https://www.robinwieruch.de/react-hooks-fetch-data) mentioning React Hooks, and confirmed it was appropriate and the right way to approach by looking at the [official React documentation](https://reactjs.org/docs/hooks-effect.html)

I could make a separate class to contain state here, but it seems like React Hooks are a very useful tool in general as well, and have lots of carryover into other aspects of React. From my quick reading: React Hooks are a way to maintain and update state without writing a class, so you can use them in a standalone file or function.

>The Effect Hook lets you perform side effects in function components:
> ... **Data fetching**, ... are all examples of side effects.