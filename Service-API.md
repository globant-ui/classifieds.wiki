# Classifieds Service API

### **Listing API**
* [Get Listing By Id](http://in-it0289/ListingAPI/api/Listings/GetListingById?id=5864ba32cdc5c213e406b786)
* [Get Listing By Category](http://in-it0289/ListingAPI/api/Listings/GetListingsByCategory?Category=Automobile)
* [Get Listing By Sub Category](http://in-it0289/ListingAPI/api/Listings/GetListingsBySubCategory?subCategory=Car)
* [Get Top Listing (Default 10 listings)](http://in-it0289/ListingAPI/api/Listings/GetTopListings)
* [Get Top 5 records](http://in-it0289/ListingAPI/api/listings/gettoplistings?noOfRecords=5)
* Post Listing (Add)
* Update Listing
* Delete Listing

### **Search API**
* [Full Text Search](http://in-it0289/SearchAPI/api/Search/GetFullTextSearch?searchText=Automobile)  Text = "Automobile"

### **Master Data API**
* [Category Suggestion](http://in-it0289/MasterDataAPI/api/category/GetCategorySuggetion?categoryText=Hou)   Text = "Hou"

* [Categories and SubCategories](http://in-it0289/MasterDataAPI/api/category/GetAllCategory)

### **Header Required To access API after Google sign(Test data)**
* AccessToken: 06a96321055948989a96876a7dad9317
* UserEmail: santosh.kale@globant.com
