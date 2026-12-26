# AI Structured Output Extractor

A small API that reads plain text and returns the name, company, role and email as JSON.

## How it works

1. You send text to the `/extract` endpoint.
2. The app asks an OpenAI model (`gpt-4o`) to find the four fields.
3. Pydantic checks the shape of the result, and the API returns it as JSON.

If a field is missing from the text, its value is `null`. If the model does not return valid JSON, all four fields are `null`.

## Built with

Python, FastAPI, Pydantic and the OpenAI API

## How to run

Install the libraries:

    pip install -r requirements.txt

Create a `.env` file with your own OpenAI API key. Never upload this file.

    OPENAI_API_KEY=your_api_key_here

Start the API:

    uvicorn app.main:app --reload

Then open http://127.0.0.1:8000/docs to try it in your browser.

## Example

Request to `POST /extract`:

```json
{ "text": "Hi, I'm Sara Lee, a project manager at Example Corp. Email: sara@example.com" }
```

Expected response:

```json
{
  "name": "Sara Lee",
  "company": "Example Corp",
  "email": "sara@example.com",
  "role": "project manager"
}
```

## Files

- `app/main.py`: API endpoints
- `app/schemas.py`: request and response models
- `app/services.py`: turns the model output into a response
- `app/llm_clients.py`: prompt and OpenAI call

## Possible improvements

- Add tests
- Return a clear error when the model output is not valid JSON