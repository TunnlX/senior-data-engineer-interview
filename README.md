# Who watched what?

We’ve started receiving viewing data from a television provider. Sales wants to tell networks how many households watch their programming each day.

You have a sample of what we’ve received so far. Build something Sales can use that we can run again as new files arrive. You decide what to deliver and how to present it.

I’m the Product Manager who requested this. Ask me questions as you go. Talk me through the choices you make, what you find and how you’ll know whether the results are ready to share.

## Working here

You have 50 minutes for the exercise. Use the AI coding agent as you would at work. Prioritize what matters most if you run short on time.

The files under `data/` are synthetic. Keep the originals intact. Write your work anywhere else in this folder. Python 3.12, pandas, PyArrow, DuckDB 1.4.4 and SQLite are ready to use.

- Run a script with `.venv/bin/python your_script.py`.
- Start a Python prompt with `.venv/bin/python`.
- For SQL with DuckDB, use `import duckdb` in Python.
- If you prefer uv, use `uv run --locked --offline --no-cache python your_script.py`.

Leave a way to rerun what you built. Be ready to show what you trust and what still needs work.

### Optional orchestration

Prefect is installed. You can run a flow as a Python script without any setup.

If you want the dashboard, use two terminals from the project root.

1. Run `.venv/bin/prefect --no-prompt server start` and leave it running.
2. In the second terminal, run `export PREFECT_API_URL=http://127.0.0.1:4200/api`, then run your script.
3. Open port 4200 from the Codespaces **Ports** panel or visit [localhost:4200](http://localhost:4200) locally.
