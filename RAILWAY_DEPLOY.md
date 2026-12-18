# Railway deployment notes

## Deploy
1. Push this project to a **private GitHub repository**.
2. In Railway, create a project from that GitHub repository.
3. Railway should detect Python and install `requirements.txt`.
4. The included `Procfile` starts the service with Gunicorn:
   `gunicorn --bind 0.0.0.0:$PORT app:app`
5. Deploy and inspect the build and deploy logs.

Python is set to 3.11 because the checked-in Protocol Buffer modules
declare generated-code version 7.35.1.

## Important checks before making the repository public
- `users.json` contains account records and password hashes. Do not
  publish it in a public repository. Keep the repository private and
  rotate any credentials that may have been exposed.
- The application source (`app.py` and `br_engine.py`) is heavily
  obfuscated. Static compilation succeeds, but the actual web entry
  point, runtime imports, authentication behavior, and API calls could
  not be safely verified without executing the obfuscated program.
- The Procfile assumes the WSGI application is exported as `app` from
  `app.py`. If Railway reports `Failed to find attribute 'app'`, the
  obfuscated source exports a different name or has a different
  startup mechanism; inspect that source before changing the command.
- The app stores user state in `users.json`. Railway's filesystem is
  ephemeral unless a persistent volume is configured. The obfuscated
  source does not reveal a safe, verified way to relocate this file,
  so user data may reset after redeploy/restart. Do not attach a volume
  over the project root; that can hide the deployed application files.
- The app contacts third-party Free Fire/Garena endpoints. Their
  availability, compatibility, and permission to use them are outside
  this deployment check.

## What was checked
- All Python files pass `python -m py_compile`.
- The four Jinja templates and the guild emblem are present.
- The archive did not include a Procfile, Python version selector,
  Git ignore rules, deployment instructions, or web-server dependency.
- No original application Python modules, templates, image assets, or
  `users.json` data were edited by this deployment preparation.
