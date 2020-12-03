Frontend Language / Framework:

Backend Language / Framework: Python / Flask for API calls.

I've used Python and Flask before for this exact purpose and since I predict React and the web development side will take up longer than estimated I needed a good, safe option for the backend.


Challenges:
1. In terms of issues, CORS raining on my parade. (Can't just send a "simple" request from Frontend-Backend, because I'm using an 'application/json' header to make my code simpler and more easily readable. 

https://enable-cors.org/server_flask.html

2. Javascript array concatenation wasted a lot of my time... you have to assign the result, it doesn't actually concatenate the arrays and save to the first like every other language.

Things to Improve On:

1. Not bypassing Cors to make a more elegant program, 
Setting a header: Access-Control-Allow-Origin on Flask that ONLY allows the React server/port.

2. Set up a proper database connection to the backend. This part I did not do out of time constraints, but setting up a simple schema / model for the cities and measurements; and saving to disk rather than keeping in RAM by running the python program. (I've used pymysql before, very straightforward.)

3. Input validation / sanitization. For quicker testing turnaround, there is no input validation for entering a measurement, or sanitization outside of the defaults in React / Flask requests. Very important security vulnerability / feature.

4. Distributing the forms in different files. For ease of testing and prototyping I made good use of React Hooks to have state while still keeping everything in an App "function." This greatly reduced the amount of code I had to write, but for bigger and more feature complete products this would not scale.
