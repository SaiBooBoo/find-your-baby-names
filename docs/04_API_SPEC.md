# API Specification

Base URL:
api/

## GET /api/names

Returns paginated names.

Query Params:
- gender
- search
- page
- limit

Response:

{
  "data": [],
  "pagination": {}
}

## GET /api/names/[slug]

Returns name detail.

Response:

{
  "name": "",
  "meaning": "",
  "gender": ""
}

## POST /api/suggestions

Generate AI name suggestions.

Request:

{
  "gender": "boy",
  "traits": ["brave", "wise"]
}

Response:

{
  "suggestions": []
}