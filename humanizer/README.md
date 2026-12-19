# Rykhet AI Humanizer notebooks

Notebooks for the [Rykhet AI Humanizer](https://humanizer.rykhet.com/), which rewrites AI-sounding text sentence by
sentence so it reads like a person wrote it. They let the Humanizer use the free GPU of your own Google Colab or
Kaggle account, for computers with no graphics card or a slow one.

| Notebook | What it does |
|---|---|
| `colab.ipynb`, `kaggle.ipynb` | On the Humanizer page, click the GPU badge and choose **A free GPU in your own Colab or Kaggle**: the notebook opens, you press Run (on Kaggle, **Run All** at the top), and the page shows the install and connects by itself. If the notebook shows a 6-character code, enter it on the page. You paste nothing into the notebook. |

**Your text stays private.** It goes from your browser to your own notebook only (through a free Cloudflare tunnel),
never to humanizer.rykhet.com.

The notebook holds one short cell: it runs a script from humanizer.rykhet.com, or says plainly why it cannot (on Kaggle,
usually Internet switched off in the Settings menu). The Rykhet rewriting model comes encrypted
from humanizer.rykhet.com and is unlocked in the notebook's memory with the key your signed-in Humanizer page hands
over (a free Rykhet account). The AI detector and the meaning-check model come from Hugging Face.

**Read this first.** The rules for free notebooks do not allow using a notebook as the engine of another website
or through a tunnel (Colab's FAQ; Kaggle's rules are similar). These notebooks do that, so the session may be
stopped and the account restricted: you use them at your own risk.

More Rykhet tools that can use a free notebook GPU are in the other folders of [rykhet/notebooks](https://github.com/rykhet/notebooks).
