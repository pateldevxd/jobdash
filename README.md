# Werkstudent ML Google Dorks

Google dorks for finding Werkstudent (working student) jobs in machine learning and AI in Germany.

| File | What it has |
|---|---|
| `werkstudent_ml_dorks.txt` | Main list, sorted into sections. Dorks marked `[TESTED x/y]` were scored on a test run of 168 results (x = real ML job ads out of y results). Also has filters and the dorks that scored badly. |
| `werkstudent_ml_dorks_30_new.txt` | 30 more dorks that haven't been tested yet, one per line, ready to import into a dork tool. |

## Tips

- `intitle:"Werkstudent"` plus a specific ML term (GenAI, MLOps, LLM, KI) gives the best results.
- To get only job ads straight from companies, add `-site:indeed.com -site:stepstone.de -site:xing.com -site:glassdoor.de`.
- In Google, use **Tools → Past week** for fresh jobs.
