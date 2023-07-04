The API is a standard REST one that requires JWT authentication for every request. The API schema is defined [here](https://storage.googleapis.com/liteweight-api-documentation/apiDocs.html).

The code itself is pretty easy to follow I think. It follows just a simple command dispatcher pattern. The controller matches the requests and dispatches a command to execute. There are articles written by people a lot smarter than me to describe the benefits of this pattern, but one of the main reasons I liked it for this API is that I don't have a service file with thousands of lines (each command has its logic encapsulated in its command file).


Below is a architecture diagram of the API and how the frontend interacts with it
![image](https://github.com/joshrap67/LiteWeightApi/assets/36081235/eb9e2d28-2508-4c7e-a111-c15bc3641211)
