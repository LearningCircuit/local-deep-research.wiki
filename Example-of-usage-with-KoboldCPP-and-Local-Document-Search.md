** this page was provided to the repo by @lrex93497 **

https://github.com/lrex93497/local-deep-research/wiki/Installation/171231499c165998388e9a0640673973981df4d7


KoboldCPP can serve as a local LLM backend for this project, acting as an alternative to Ollama. This is achieved by communicating with KoboldCPP through its OpenAI-compatible API.

First, you need to obtain the API endpoint URL. KoboldCPP enables this feature by default, and the endpoint is shown in its CLI output after the service starts successfully with a model loaded. You should see something like:

  ```
  Starting OpenAI Compatible API on port 5001 at http://localhost:5001/v1/
  ```

In this case `http://localhost:5001/v1/` is the endpoint.

Now, back to this project, follow the aforementioned instruction to run cookiecutter commend. 
  ```
  cookiecutter cookiecutter-docker/
  ```

In here when it asks you `enable_ollama`, you can type 'n' and press Enter to disable it if you don't want to use Ollama.

Next, go to `docker-compose.default.yml` and modify at "ports:" like below

  ```
  ports:
      - "5000:5000"
      - "5001:5001"
  ```
This will expose port 5001 of the container. The 5001:5001 should be changed to the specific port of your API endpoint. For example, if you're using port 6000, it should be written as 6000:6000.

Then at `environment:`, add:
  ```
      - LDR_LLM_PROVIDER=OPENAI_ENDPOINT
      - LDR_LLM_OPENAI_ENDPOINT_URL=http://host.docker.internal:5001/v1/
      - OPENAI_API_KEY=your_key
      - LDR_OPENAI_API_KEY=your_key
  ```

The LDR_LLM_OPENAI_ENDPOINT_URL is modified from the endpoint url obtained before, changing from `http://localhost:5001/v1/` to `http://host.docker.internal:5001/v1/`. This makes the container communicate with the localhost API endpoint. Put the respective url instead if your endpoints is not default.

For the API key, KoboldCPP doesn't have one set by default, so you can remove the two API key environment variables mentioned above or enter a random key. If you've already set a key, replace `your_key` with the actual key you're using.

In the `volumes:` section under `local-deep-research:`, add the folder containing your documents from the host machine and map it to the container's internal storage.
   ```
   - N:\examplehostdocumentlocation\:/docrag/
   ```

The document inside host `N:\examplehostdocumentlocation\` will be mapped to `/docrag/` inside the container.

Next, follow the docker compose guide and getting the web service up and running. When started, visit `localhost:5000`  to access the project's local webpage. Navigate to `Setting` -> `LLM General` -> `LLM Provider`, you should see that the `LLM Provider` is set to "Custom OpenAI Endpoint" and the "LLM Model" is listed as `Koboldcpp/yourmodelname (Custom)`. This indicates LLM backend is now powered by KoboldCPP.

Then go to `Setting` -> `LLM Parameters`, and set `Context Window Size` to match the `Context size` in KoboldCPP.

Finally, go to `Setting` -> `Personal Notes` -> `Paths` and add the path where the documents are stored.  This path should have been mapped earlier, in this case, `/docrag/`:

   ```
   [
   "/docrag/"
   ]
   ```

Setup is complete. You can now use this project with KoboldCPP.
