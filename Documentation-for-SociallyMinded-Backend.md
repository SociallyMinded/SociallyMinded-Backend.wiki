# REST API Reference

- Documentation for all REST APIs in SociallyMinded Backend
- Path : http://localhost:8080/SociallyMinded-war/webresources/ [api path]

## Customer

### GET

`/entity.customer` 
- Returns all customers

`/entity.customer/{id}` 
- Returns customer by ID

`/entity.customer/findCustomerByUsername/{username}` 
- Returns customer by username of customer

`/entity.customer/count` 
- Returns total number of entries in Customer table

### POST

`/entity.customer` 
- Create a new customer

### PUT

`/entity.customer/{id}` 
- Update customer details


## Social Enterprise

### GET
`/entity.socialenterprise`
- Returns all social enterprises

`/entity.socialenterprise/{id}`
- Returns social enterprise by id 

`/entity.socialenterprise/findSocialEnterpriseByName/{enterprise_name}`
- Returns social enterprise by enterprise name

`/entity.socialenterprise/count`
- Returns total number of entries in Social Enterprise Table

### POST

`/entity.socialenterprise`
- Create a new Social Enterprise

### PUT

`/entity.socialenterprise/{id}`
- Update social enterprise details

## Product

### GET

`/entity.product`
- Returns all products

`/entity.product/{id}`
- Returns product by ID

`/entity.product/findProductByName/{product_name}`
- Returns product by name

`/entity.product/findProductsByEnterpriseId/{enterpriseId}`
- Returns products sold by a social enterprise using enterprise ID

`/entity.product/findProductByEnterpriseName/{enterprisename}`
- Returns products sold by a social enterprise using enterprise name

`/entity.product/count`
- Returns total number of entries in Product table

### POST

`/entity.product/`
- Create a new product

### PUT
`/entity.product/{id}
- Update product details

### DELETE
`/entity.product/{id}`
- Delete the product



