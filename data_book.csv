import requests
from bs4 import BeautifulSoup
import pandas as pd

url = "http://books.toscrape.com"

response = requests.get(url)
soup = BeautifulSoup(response.text,"html.parser")

book_list = []

books = soup.find_all("article",class_="product_pod")

for book in books[:20]:
    title = book.h3.a["title"]
    price = book.find("p",class_="price_color").text
    book_list.append({"title": title,"price":price})

df = pd.DataFrame(book_list)

df["price"] = df["price"].str.extract(r'(\d+\.\d+)').astype(float)
df["price_inr"] = (df["price"] * 105).round(2)

df = df.drop(columns=["price"])

df = df.rename(columns={"price_inr": "Price (INR)"})

df.to_csv("data_book.csv",index = False)

print("data nekal geya hai aur data_book.csv file main save ho geya hai")

print(df)

   