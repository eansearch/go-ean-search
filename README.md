# go-ean-search

A Go module for EAN, GTIN and ISBN name lookup and validation using the API on https://www.ean-search.org

All API operations, with examples in other languages, are described in the [API introduction](https://www.ean-search.org/ean-api-intro.html).
`BarcodePrefixSearch()` finds all products whose EAN starts with a given prefix, e.g. all products of one manufacturer: see [how EAN prefix search works](https://www.ean-search.org/blog/ean-prefix-search.html).

```go
package main

import (
	eansearch "github.com/eansearch/go-ean-search"
	"fmt"
	"os"
)

func printProduct(p eansearch.Product) {
	fmt.Println("EAN:\t", p.Ean)
	fmt.Println("\t Name:", p.Name)
	fmt.Println("\t CategoryID:", p.CategoryID)
	fmt.Println("\t CategoryName:", p.CategoryName)
	fmt.Println("\t IssuingCountry:", p.IssuingCountry)
}

func printExtProduct(p eansearch.ExtProduct) {
	fmt.Println("EAN:\t", p.Ean)
	fmt.Println("\t Name:", p.Name)
	fmt.Println("\t CategoryID:", p.CategoryID)
	fmt.Println("\t CategoryName:", p.CategoryName)
	fmt.Println("\t GoogleCategoryID:", p.GoogleCategoryID)
	fmt.Println("\t IssuingCountry:", p.IssuingCountry)
}

func main() {
	var extproducts []eansearch.ExtProduct
	var products []eansearch.Product
	var more bool
	var err error
	var country string

	// get an API token at https://www.ean-search.org/ean-database-api.html
	token := os.Getenv("EAN_SEARCH_API_TOKEN");
	eansearch.SetToken(token)

	extproducts, err = eansearch.BarcodeLookup("5099750442227", eansearch.English)

	if err != nil {
		fmt.Println(err)
	} else if len(extproducts) == 0 {
		fmt.Println("No results found")
	} else {
		printExtProduct(extproducts[0])
	}

	products, err = eansearch.ISBNLookup("1119578884")

	if err != nil {
		fmt.Println(err)
	} else if len(products) == 0 {
		fmt.Println("No results found")
	} else {
		printProduct(products[0])
	}

	products, more, err = eansearch.ProductSearch("esprit pullover", 0, eansearch.English)
	// products, more, err = eansearch.SimilarProductSearch("esprit whateverelsenotfound pullover", 0, eansearch.English)

	if err != nil {
		fmt.Println(err)
	} else if len(products) == 0 {
		fmt.Println("No results found")
	} else {
		for _, p := range products {
			printProduct(p)
		}
		if more {
			fmt.Println("More results available")
		}
	}

	products, more, err = eansearch.BarcodePrefixSearch("40620999", 0, eansearch.AnyLanguage)

	if err != nil {
		fmt.Println(err)
	} else if len(products) == 0 {
		fmt.Println("No results found")
	} else {
		for _, p := range products {
			printProduct(p)
		}
		if more {
			fmt.Println("More results available")
		}
	}

	ean := "5099750442227"
	country, err = eansearch.IssuingCountryLookup(ean)

	if err != nil {
		fmt.Println(err)
	} else {
		fmt.Printf("EAN %s was issued in %s\n", ean, country)
	}


        ean = "5099750442228"
        valid, err := eansearch.VerifyChecksum(ean)

        if err != nil {
                fmt.Println(err)
        } else {
                if (valid) {
                        fmt.Printf("EAN %s is VALID\n", ean)
                } else {
                        fmt.Printf("EAN %s is INVALID\n", ean)
                }
        }

        // find the Amazon ASIN for a barcode, and the barcode for an ASIN
        asin, err := eansearch.FindAsinForEan("9781119578888")
        if err != nil {
                fmt.Println(err)
        } else {
                fmt.Println("ASIN:", asin)
                ean, err = eansearch.FindEanForAsin(asin)
                if err == nil {
                        fmt.Println("EAN for ASIN", asin, "is", ean)
                }
        }

        // find the Library of Congress control number (LCCN) for a barcode, and the barcode for an LCCN
        lccn, err := eansearch.FindLccnForEan("9781119578888")
        if err != nil {
                fmt.Println(err)
        } else {
                fmt.Println("LCCN:", lccn)
                ean, err = eansearch.FindEanForLccn(lccn)
                if err == nil {
                        fmt.Println("EAN for LCCN", lccn, "is", ean)
                }
        }

        ean = "5099750442227"
        image, err := eansearch.BarcodeImage(ean)

        if err != nil {
                fmt.Println(err)
        } else {
                //fmt.Print("Content-Type: image/png\n\n")
                //fmt.Printf("%s", image)
                _ = image
                fmt.Println("Barcode image received")
        }

        credits, err := eansearch.CreditsRemaining()
        if err == nil {
                fmt.Println("API credits remaining:", credits)
        }

}
```

Also available for Python, Rust, Java and many other languages: see the [EAN-Search API libraries](https://www.ean-search.org/ean-libraries.html).
