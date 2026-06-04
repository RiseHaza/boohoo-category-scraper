[Boohoo Category Scraper](https://apify.com/jackwenyoung/boohoo-category-scraper?fpr=data)

## What does this scraper do?

Boohoo Category Scraper will scrape all products details from Boohoo.com based on the category links you provide.

## How much will it cost to scrape?

Boohoo Category Scraper is efficient and cheap to run.
It will only cost $0.13 per 1000 requests on top of the monthly rental fee.

## Why scrape Boohoo products?

- Monitor the performance of categories and subcategories on Amazon so you can put the performance of your products into context.
- Discover up-and-coming brands and products to benchmark your performance within its category based on views, conversions, and reviews.
- Fine-tune your advertising and messaging.
- Use Boohoo data to give you an edge in competitive intelligence.

For more inspiration, check out [how web scraping is transforming e-commerce analytics](https://apify.com/industries/ecommerce-and-retail).

## How to scrape

You can fill the `Start URLs` with the category links you want to scrape.
Don't forget to increase the `Max Requests per Crawl` if the products number is large.

## Example results

The output of Boohoo Category Scraper is stored in a dataset and will look something like this:

```
[{
  "url": "https://www.boohoo.com/short-sleeve-textured-tonal-check-shirt/BMM52431.html?color=105",
  "title": "Short Sleeve Textured Tonal Check Shirt",
  "priceCurrency": "GBP",
  "original_price": 20,
  "discount_price": 14,
  "discount_percent": "30% OFF",
  "color": "black",
  "sizes": [
    "XS",
    "S",
    "M",
    "L",
    "XL"
  ],
  "product_image_urls": [
    "https://media.boohoo.com/i/boohoo/bmm52431_black_xl/male-black-short-sleeve-textured-tonal-check-shirt?w=414&qlt=default&fmt.jp2.qlt=70&fmt=auto&sm=fit 1x",
    "https://media.boohoo.com/i/boohoo/bmm52431_black_xl_1/male-black-short-sleeve-textured-tonal-check-shirt?w=414&qlt=default&fmt.jp2.qlt=70&fmt=auto&sm=fit 1x",
    "https://media.boohoo.com/i/boohoo/bmm52431_black_xl_2/male-black-short-sleeve-textured-tonal-check-shirt?w=414&qlt=default&fmt.jp2.qlt=70&fmt=auto&sm=fit 1x"
  ],
  "product_details": "\nStay in check with our range of men's checked shirts. Layer your checked shirt with a plain t-shirt for that iconic look or button up a long sleeve checked shirt for formal events. With the right print, whether it's a men's red check print shirt or a staple monochrome piece, you can't go wrong this season. Style: Checked ShirtDesign: CheckFabric: PolyesterLength: RegularSleeve Length: Short Sleeve\n98% Polyester 2% Elastane. Model is 6'1 and wears size M\n\nCheck your size here: \n\nSize guide\n\n\n\n\n#BMM52431\n\n\n\n \n"
}]
```