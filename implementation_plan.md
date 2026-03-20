# Project Setup and Backend Fixes

This plan outlines the steps to configure the backend, fix bugs, and ensure the `passport-photo-pro` website is fully working using the provided `remove.bg` API key.

## Proposed Changes

### Configuration
#### [NEW] .env
Create `.env` file to store the API key securely.
- Add `REMOVE_BG_API_KEY=vkbBPPJ9skzwzSavzRrLfUGf`.

### Backend App ([app.py](file:///e:/opencode/passport-photo-pro/app.py))
#### [MODIFY] app.py
- **Remove Cloudinary Dependency**: The user did not provide Cloudinary keys, and the app currently fails if they are missing. I will remove the Cloudinary upload and AI enhance steps from [process_single_image](file:///e:/opencode/passport-photo-pro/app.py#27-91).
- **Simplify Image Processing**: [process_single_image](file:///e:/opencode/passport-photo-pro/app.py#27-91) will now only use the `remove.bg` API. After the background is removed, it will directly apply the white background and return the PIL image.
- **Robust Error Handling**: Ensure all exceptions (like network errors, missing files) are gracefully caught in `/process` and return the appropriate JSON error response and HTTP status code (400, 410, 429, 500) so the frontend displays the correct notification.
- **Remove Cloudinary Imports**: Remove `cloudinary` and `cloudinary.uploader` imports and configurations.

### Requirements ([requirements.txt](file:///e:/opencode/passport-photo-pro/requirements.txt))
#### [MODIFY] requirements.txt
- Remove `cloudinary==1.44.1` since it's no longer used.

## Verification Plan

### Automated Tests
- Run `python -m venv venv` and `.\venv\Scripts\activate` to set up the environment.
- Run `pip install -r requirements.txt`.
- Run `python app.py` to start the Flask server.
- Verify there are no startup errors.

### Manual Verification
- Ask the user to open `http://localhost:5000` in their browser.
- Upload a test photo (with a person/face) and confirm that the background is successfully removed and the PDF sheet is generated and downloaded correctly.
- Upload a random non-face image to verify that the `face_detection_failed` error is correctly handed and displayed to the user.
