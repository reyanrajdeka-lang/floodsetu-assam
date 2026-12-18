# FloodSetu — Product Requirements

## Summary
FloodSetu is a simple, mobile friendly preparedness companion for people who need quick guidance before or during flooding. It brings a condition based risk check, shelter search, preparedness checklist, English/Hindi toggle, and emergency SOS card into one page.

## Users and goals
- Residents who want to understand warning signs and decide on a safer next step.
- Families preparing a go bag or evacuating.
- People who need a quick emergency calling and information card.

## MVP features

### 1. Flood Risk Checker
Ask the user to choose observed conditions (official evacuation notice, rapidly rising water, nearby flooding, heavy rain, or no immediate signs). Return a plain language guidance level and next steps. The result is a preparedness aid, not a forecast, official warning, or substitute for local authorities. Do not infer risk from an unverified location or present a numeric probability.

### 2. Shelter Finder
Let users search sample shelter entries by locality and see name, area, and accessibility notes. Clearly label entries as illustrative examples that are not verified or live locations. In a production release, replace these with a maintained, authoritative local feed and show its source and update time.

### 3. Checklist
Show actionable before/during-flood items. Let users mark items complete and retain their progress in the browser on that device.

### 4. Language Toggle
Provide English and Hindi UI copy and allow switching without losing checklist progress.

### 5. SOS Card
Keep a prominent call action and a compact information card for name, number of people, location/address, and medical needs that a user can read to responders. India emergency number 112 is included. The app does not send the card or place a call automatically.

## Safety and trust
- Put evacuation instructions from local authorities first; advise moving to higher ground when safe, avoiding floodwater, and not walking/driving through it.
- Never imply this app provides live alerts, verified shelter availability, or rescue dispatch.
- Keep emergency access obvious and avoid asking for personal data to use other features.
- Label sample shelter data prominently; do not use fabricated entries as operational recommendations.

## MVP acceptance criteria
- Runs locally with Python's standard library and no external dependencies.
- All five features are reachable from one responsive page.
- Risk output changes based on selected conditions and includes appropriate action guidance.
- Shelter search filters the illustrative list and communicates its limitations.
- Checklist state survives refresh on the same browser/device.
- English/Hindi toggle updates primary UI labels.
- SOS card includes a tap-to-call 112 link and editable details.

## Out of scope
Live river/weather feeds, geolocation, verified shelter directories, user accounts, SMS dispatch, and official emergency alerting.

## Run
From this folder: `python app.py`, then open `http://127.0.0.1:8000`.
