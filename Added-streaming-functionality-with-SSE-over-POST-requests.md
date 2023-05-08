## [Implementing Streaming using SSE over POST](https://github.com/AVGVSTVS96/flaskGPT/commit/7f9c396cb332709c9a98cb948e940cdeb222ee8a)
The streamingSSE branch makes [several changes](https://github.com/AVGVSTVS96/flaskGPT/commit/7f9c396cb332709c9a98cb948e940cdeb222ee8a) to switch from the URL query parameter
method in the urlStreaming branch to the new method that uses Server-Sent Events (SSE) with POST requests:

### 1. Modify Flask route for /gpt4 endpoint to accept POST requests

### 2. Update receiving user input and message history in app.py:
   - Replace request.args.get() with request.json.get() in gpt4() function.

### 3. Update sending user input and message history in main.js
   - Replace GET request with a fetch() POST request containing a JSON object
     in the request body.

### 4. Implement SSE for streaming GPT model output
   - Remove formatting of SSE in generate() function
   - Wrap the generated response in an app.response_class() call to create a
     Flask Response object with the appropriate SSE content type.

### 5. Update JavaScript code to handle streaming responses
   - Replace EventSource with a fetch() POST request in main.js.
   - Read the response stream using response.body.getReader().
   - Modify the response handling function to process incoming chunks of the GPT
     model's response.
   - Extract the actual content from the response data string.

These changes transition the project from the URL query method to the more
efficient and secure SSE over POST method for sending user input and message
history to the server in the request body of the POST request and streaming the GPT model's output as an event-stream

## [Fixing new [DONE] message problem](https://github.com/AVGVSTVS96/flaskGPT/commit/7f9c396cb332709c9a98cb948e940cdeb222ee8a)
The first working version of streaming using POST request body to carry message history and user input was introduced in this [commit](https://github.com/AVGVSTVS96/flaskGPT/commit/7f9c396cb332709c9a98cb948e940cdeb222ee8a) but was not exactly implemented correctly. 

- It added code that yielded a [DONE] message in the `app.py`, causing it to become appended to assistant responses on rare occasions. 
- To interact with the [DONE] message, a condition was added to `main.js`. This condition relied on the [DONE] message before appending the assistant response to the messages array. 

This was unnecessary because the Fetch API's reader provides a done attribute to indicate the end of the stream. This redundant code was removed in this [commit](https://github.com/AVGVSTVS96/flaskGPT/commit/f5dec68ceec5e444c94a7336a95aa2bb642ec43b). 
- During the event-stream, chunks are directly appended to the message element in the UI. 
- When the stream ends, the Fetch API returns a done attribute and the assistant's response is added to the messages array.