# FloodSetu

FloodSetu is a mobile friendly flood preparedness guide. It includes a condition based risk checker, illustrative shelter examples, a preparedness checklist, English and Hindi text, and an emergency information card.

## Run locally

Requires Python 3. Run:

```bash
python app.py
```

Then open <http://localhost:8000>.

## Live Demo on Render

1. Push this project to a GitHub repository.
2. In Render, choose **New +** → **Blueprint** and connect the repository. Render will read `render.yaml` and create the free Python web service.
3. Wait for the deployment to finish, then open the `onrender.com` URL shown on the service page.
4. Future pushes to the connected branch will trigger a new deployment.

Render supplies the `PORT` environment variable; the app listens on it. When running locally, it defaults to port `8000`.

## Notes

Shelter entries are illustrative examples, not verified or live locations. The app does not provide live flood alerts or replace instructions from local authorities. It has no third party Python dependencies.
