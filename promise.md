Welcome to the FavCode_Nairaland_Assignment wiki!
import pandas as pd
`import requests as req
from bs4 import BeautifulSoup
import re as regex
from datetime import datetime
import seaborn as sns`
`url = 'https://www.nairaland.com'
raw_html = req.get(url)

html_data = raw_html.text

soup_data = BeautifulSoup(html_data, 'lxml')`