# AI Detector notebooks

Notebooks for the [Rykhet AI Detector](https://aid.rykhet.com/), which shows how much of a text was written by a
person and how much by AI, sentence by sentence. They let the detector use the free GPU of your own Google Colab or
Kaggle account, for a computer without a usable graphics card or one that is too slow.

| Notebook | What it does |
|---|---|
| `colab.ipynb`, `kaggle.ipynb` | On the AI Detector page, click **Use a free cloud GPU**: the notebook opens, you run it (on Kaggle with **Run All**, the double arrow at the top) and enter the code it shows on the page (on Colab it usually connects by itself), and the page shows the setup and connects (about 2 minutes). You upload nothing to the notebook. |

**Read this first.** The rules for free notebooks do not allow using a notebook as the engine of another website
or through a tunnel (Colab's FAQ; Kaggle's rules are similar). These notebooks do that, so the session may be
stopped and the account restricted: you use them at your own risk.

Your text goes from your browser to your notebook only, never to aid.rykhet.com. The detector models
([tabularis.ai](https://huggingface.co/tabularisai/ai-text-detection), MIT, and
[tropa-mini](https://huggingface.co/wasitaigeneratedcom/tropa-mini-ai-text-detector), Apache-2.0) download from
Hugging Face.

More Rykhet tools that can use a free notebook GPU are in the other folders of [rykhet/notebooks](https://github.com/rykhet/notebooks).
