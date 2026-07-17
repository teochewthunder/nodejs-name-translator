# NodeJS Chinese Name Transliterator

## Modules
- `npm install --save express`
- `npm install --save express-handlebars`

## View
- Overlay displays a waiting message while the `async` operation fetches data.
- Textbox. Maximum 4 characters.
- Checkboxes, each one representing a different language.
- Placeholders for transliterated values.
- Placeholder for displaying errors.
- Button for triggering process.

## Front-end
- Function to determine if a string contains on Chinese characters.
- Constructs a prompt from the languages selected.
- Call to back-end, sending the prompt across.
- Upon receiving response, populate the appropriate placeholders with transliterated values.

## Back-end
- Sends the prompt to OpenAI's `completions` API endpoint.
- Retrieves data and sends a JSON-encoded string to front-end.
