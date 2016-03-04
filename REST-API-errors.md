# Error codes

## HTTP Status Codes

REST API requests can return following [HTTP status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes):

| Code | Text | Description |
|------|------|-------------|
| 200  | OK   |Success!     |
| 401  | UNAUTHORIZED | Apptoken is not provided or invalid or expired or does not allow this operation |
| 404  | NOT FOUND | Requested resource is not found. For example, video with this ID does not exist; subtitle with this ID does not exist or does not belong to this video.|
| 500  | INTERNAL SERVER ERROR   | Unknown error |

## Error Messages

When REST API returns an error, it usually provides the error message within the response:

``{"message": "Subtitle id '3' doesn't belong to video some-video-id"}``

|Text | Description |
|-----|-------------|
| Application not found | Application with provided API key does not exists. Returned by /app/<key>/token endpoint |

