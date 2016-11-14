### Module: src.services.postService

Fetch posts from server, mock the response and create a recursive JSON tree.


#### Function: fetchPosts

Fetch posts from the server with a http request to the dedicated posts API.

**Param**: The discussion ID. -> Type: Number

**Return**: The posts promise. -> Type: Function


#### Function: _buildPost

Get only data used by the app from the API response and build an array.

**Param**: The response from the server. -> Type: JSON

**Return**: The list of posts. -> Type: Array


#### Function: _buildPostsTree

Build a recursive Json tree with parent and children posts.

**Param**: An array of posts. -> Type: Array

**Return**: A Json tree. -> Type: JSON