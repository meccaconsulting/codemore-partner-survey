# CoDe MoRe – Partner Survey

Online questionnaire for the four partners of the Interreg Slovakia–Austria project CoDe MoRe
(evaluation by mecca consulting on behalf of Wirtschaftsagentur Burgenland, December 2026).

- `index.html` – questionnaire (add `?test=1` for test submissions)
- `auswertung.html` – internal evaluation (login with the mecca consulting evaluation account)

Responses are stored in a Supabase database (EU, Frankfurt). The public key in the page can only submit
answers through the function `submit_response`; reading and deleting requires an admin login (row-level security).
The pages are generated from `survey_spec.py` (`build_html.py`, `build_eval.py`) in the project folder.
