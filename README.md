<div align="center">

<img src="assets/hero.svg" width="100%" alt="Muhammad Hashaam. Data science student. I test whether a forecast is worth acting on. Behind the name: the real wheat price in Lahore from 2021 to 2026, opening into a forecast for May 2027 with a median of about 5,600 rupees per 40 kg and an 80 percent range of about 3,400 to 9,100.">

<br>

<a href="mailto:ahmedaijaz633@gmail.com"><img src="assets/badges/email.svg" alt="Email ahmedaijaz633@gmail.com"></a>
<a href="https://www.linkedin.com/in/muhammadhashaam633/"><img src="assets/badges/linkedin.svg" alt="LinkedIn: muhammadhashaam633"></a>

</div>

<sub>The banner is real data: Lahore wheat prices in rupees per 40 kg, then a forecast <a href="https://github.com/Hashaam633/Wheat-Sell-Or-Hold/blob/main/results/prospective_2026_registration.json">saved before the outcome is known</a>. The outer band is the 80% range.</sub>

<img src="assets/stats.svg" width="100%" alt="9,944 automatic checks on one paper. 42 U.S. harvests in a registered test. 16 forecasting methods compared. 1 conference paper as co-author.">

## About

- **Studying:** BS Data Science, University of Management and Technology, Lahore (graduating 2027)
- **Building:** S.E.E.D.S, a final-year project for Punjab's farmers. I lead the economics part: should a farmer sell wheat now, or store it?
- **Writing:** A paper on when probabilistic price forecasts pay off for farmers
- **Presented:** *Do AI-Generated ECG Images Help?*, as a co-author, at NEECON 2026 in Dubai

## Selected work

<a href="https://github.com/Hashaam633/Wheat-Sell-Or-Hold"><img src="assets/wheat.svg" width="100%" alt="Gain from the full forecast over a single number, in percent of the harvest price. Pakistan: minus 0.36, interval minus 2.48 to plus 1.76. United States: minus 0.01, interval minus 0.35 to plus 0.31. United States, very risk-averse farmer: plus 1.02, interval 0.14 to 2.15."></a>

### Wheat: sell or hold?

**A farmer has just harvested. Sell today, or store the grain and wait?** With my co-authors, I compared 16 forecasting methods, from seasonal rules to transformers, and scored them by what the farmer would have earned.

- On average revenue, the full forecast brought **no detectable gain** over a single number, in Pakistan or in the U.S.
- For very risk-averse farmers it was worth about **1% of the harvest price** in the U.S. data. That result is exploratory.
- The U.S. test was **registered before it was run**, on 42 harvests of wheat, corn and soybeans.
- Separate code recomputes the paper's numbers: **9,944 of 9,944 checks match**.

`Python` `LightGBM` `statsmodels` `DeepAR` `TFT` `Chronos` `TimesFM`

**[Code and results](https://github.com/Hashaam633/Wheat-Sell-Or-Hold)** &nbsp;·&nbsp; **[Analysis plan on OSF](https://osf.io/cgj2a)**

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/TaimourKhan2132/ecg-synthetic-research"><img src="assets/ecg.svg" width="100%" alt="Macro-F1 on real patients: 0.869 with real ECGs only, 0.887 with Gemini images added, 0.892 with simulated ECGs added too."></a>

<h3>Do AI-generated ECGs help?</h3>

<b>Conference paper, NEECON 2026. Fourth author, listed as Hashaam Ijaz.</b>

<ul>
<li>Adding synthetic ECG images to the training data raised macro-F1 on real patients from <b>0.869 to 0.892</b>.</li>
<li>My part: generating ECG images, first checks of the data, and coordination.</li>
<li>I also built the <a href="https://github.com/Hashaam633/ecg-research-project">Streamlit tool</a> that names, sorts and logs generated images.</li>
</ul>

<p><code>PyTorch</code> <code>EfficientNet</code> <code>PTB-XL</code> <code>Streamlit</code></p>

<p><a href="https://github.com/TaimourKhan2132/ecg-synthetic-research"><b>Paper code, led by Taimour Khan</b></a></p>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Hashaam633/Hierarchical-dim-reduction-oncology"><img src="assets/cancer.svg" width="100%" alt="Misclassified samples out of 161: LDA 0, linear SVM 1, k-NN 4, random forest 17."></a>

<h3>Cancer type from gene activity</h3>

<b>Five tumour types, 20,531 genes, only 801 samples.</b>

<ul>
<li>PCA cuts the genes that vary to <b>434 components</b>, fitted on the training data only.</li>
<li>On 161 held-out samples, LDA made <b>no errors</b> and a linear SVM made one.</li>
<li>The random forest was the weakest, with 17 errors.</li>
</ul>

<p><code>scikit-learn</code> <code>PCA</code> <code>t-SNE</code> <code>SVM</code></p>

<p><a href="https://github.com/Hashaam633/Hierarchical-dim-reduction-oncology"><b>Notebook</b></a></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Hashaam633/AI-Malware-Classifier-2026"><img src="assets/malware.svg" width="100%" alt="One scan: a program file is checked on VirusTotal by its hash, turned into 2,381 features, scored by a random forest or a CNN, explained with SHAP or LIME, and summarised in a report written by Gemini."></a>

<h3>Malware scanner</h3>

<b>Upload a Windows program and get a verdict with reasons.</b>

<ul>
<li>A random forest and a CNN, both trained on the EMBER 2018 data.</li>
<li>SHAP or LIME charts show which features drove the forest's score.</li>
<li>VirusTotal checks the file's hash, and Gemini writes a short report.</li>
</ul>

<p><code>PyTorch</code> <code>scikit-learn</code> <code>Flask</code> <code>SQLite</code></p>

<p><a href="https://github.com/Hashaam633/AI-Malware-Classifier-2026"><b>Code</b></a></p>

</td>
<td width="50%" valign="top">

<a href="https://github.com/Hashaam633/-DecodeLabs-Internship."><img src="assets/orders.svg" width="100%" alt="1,200 orders drawn as dots. The 309 without a coupon code are highlighted."></a>

<h3>1,200 orders, cleaned and queried</h3>

<b>Data analytics internship, DecodeLabs, 2026.</b>

<ul>
<li><b>309 blank coupon codes</b> meant "no coupon used". Dropping those rows would have lost a quarter of the data.</li>
<li>Price and quantity barely move together (r = 0.01).</li>
<li>Built a small SQL console that runs queries in the browser.</li>
</ul>

<p><code>pandas</code> <code>Excel</code> <code>SQL</code> <code>JavaScript</code></p>

<p><a href="https://github.com/Hashaam633/-DecodeLabs-Internship."><b>All three projects</b></a></p>

</td>
</tr>
</table>

## Tools

**Modelling**<br>
<img src="assets/badges/python.svg" height="26" alt="Python">
<img src="assets/badges/sklearn.svg" height="26" alt="scikit-learn">
<img src="assets/badges/pytorch.svg" height="26" alt="PyTorch">
<img src="assets/badges/lightgbm.svg" height="26" alt="LightGBM">
<img src="assets/badges/statsmodels.svg" height="26" alt="statsmodels">
<img src="assets/badges/shap.svg" height="26" alt="SHAP and LIME">

**Data**<br>
<img src="assets/badges/pandas.svg" height="26" alt="pandas">
<img src="assets/badges/numpy.svg" height="26" alt="NumPy">
<img src="assets/badges/sql.svg" height="26" alt="SQL">
<img src="assets/badges/mysql.svg" height="26" alt="MySQL">
<img src="assets/badges/sqlite.svg" height="26" alt="SQLite">
<img src="assets/badges/excel.svg" height="26" alt="Excel">
<img src="assets/badges/tableau.svg" height="26" alt="Tableau">

**Building and testing**<br>
<img src="assets/badges/flask.svg" height="26" alt="Flask">
<img src="assets/badges/streamlit.svg" height="26" alt="Streamlit">
<img src="assets/badges/n8n.svg" height="26" alt="n8n">
<img src="assets/badges/jupyter.svg" height="26" alt="Jupyter">
<img src="assets/badges/git.svg" height="26" alt="Git">
<img src="assets/badges/pytest.svg" height="26" alt="pytest">
