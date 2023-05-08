The streamingSSE branch makes several changes to switch from the URL query parameter
method in the urlStreaming branch to the new method that uses Server-Sent Events (SSE) with POST requests:

### 1. Modify Flask route for /gpt4 endpoint to accept POST requests:

### 2. Update receiving user input and message history in app.py:
   - Replace request.args.get() with request.json.get() in gpt4() function.

### 3. Update sending user input and message history in main.js:
   - Replace GET request with a fetch() POST request containing a JSON object
     in the request body.

### 4. Implement SSE for streaming GPT model output:
   - Remove formatting of SSE in generate() function
   - Wrap the generated response in an app.response_class() call to create a
     Flask Response object with the appropriate SSE content type.

### 5. Update JavaScript code to handle streaming responses:
   - Replace EventSource with a fetch() POST request in main.js.
   - Read the response stream using response.body.getReader().
   - Modify the response handling function to process incoming chunks of the GPT
     model's response.
   - Extract the actual content from the response data string.

These changes transition the project from the URL query method to the more
efficient and secure SSE over POST method for sending user input and message
history to the server in the request body of the POST request and streaming the GPT model's output as an event-stream