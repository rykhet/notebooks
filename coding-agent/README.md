# Rykhet AI Coding Agent notebooks

Notebooks for the [Rykhet AI Coding Agent](https://ca.rykhet.com), an AI coding agent in your browser that edits the
files of a folder on your computer and runs commands. They run the agent's AI model, an open coding model (Qwen
Coder), on the free GPU of your own Google Colab or Kaggle account: no strong computer or GPU is needed.

| Notebook | What it does |
|---|---|
| `colab.ipynb`, `kaggle.ipynb` | In the agent, click the AI button, then **A free cloud GPU**: the notebook opens, you press Run (on Kaggle: Run All) and enter the code it shows in the agent, and the agent shows the setup and connects by itself (about 5 minutes the first time). You upload nothing to the notebook. |

On Kaggle, first open the notebook's **Settings** menu at the top: **Accelerator > GPU T4 x2**, and **Turn on internet**
(it stays off until your account has a verified phone number, once, under
[kaggle.com/settings](https://www.kaggle.com/settings)). Then press **Run All**, the double arrow at the top.

The notebook downloads Ollama and the model straight from where they are published and opens a free Cloudflare
tunnel with a random key that only your coding agent tab gets. Your code and prompts go from your browser to your
notebook only, never to Rykhet's servers.

**Read this first.** The rules for free notebooks do not allow using a notebook as the engine of another website
or through a tunnel (Colab's FAQ; Kaggle's rules are similar). These notebooks do that, so the session may be
stopped and the account restricted: you use them at your own risk.

More Rykhet tools that can use a free notebook GPU are in the other folders of [rykhet/notebooks](https://github.com/rykhet/notebooks).
