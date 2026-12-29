# Latent Ink

Draw a handwritten character and see which latent cells turn on, and which characters those cells prefer.

A sparse autoencoder reads a 28×28 stroke. The canvas shows the cleaned drawing, the reconstruction, and the latent cells that respond. Open a cell to see the handwritten characters that turn it on most strongly.

```bash
pip install -r requirements.txt
streamlit run app.py
```
