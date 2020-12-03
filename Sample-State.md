```
{
    entities: {
            user: {
                5: {
                    id: 5, 
                    email: 'GJohnson@gmail.com
                }
            }
            products: {
                55: {
                    id: 55,
                    productName: 'Sparkly the Apotosaurus',
                    price: 199.99,
                },
                22: {
                    id: 22,
                    productName: 'Pilots Jacket',
                    price: 75.00
                }
                82: {
                    id: 82, 
                    productName: 'Spaceship',
                    price: 15000000.99
                }
            }
            addresses: {
                10: {
                    id: 10, 
                    address: '846-72 Belmont Road', 
                    city: 'Carthage',
                    country: 'United States', 
                    state: 'Missouri',
                    zipcode: '72341', 
                    phone: '2048459176'
                }
            }
            payments: {
                31: {
                    id: 31, 
                    cardNumber: 14752849187,
                    cardOwner: 'Gordon Johnson',
                    expiration: 07/23,
                    securityCode: 265
                }
            }
            orders: {
                1098: {
                    id: 1098, 
                    purchaserId: 5, 
                    productId: 55, 
                    addressId: 10, 
                    paymentId: 31,  
                    total: 199.99
                    createdAt: 11-27-2020,
                    updatedAt: 11-29-2020
                }
            }
    }
    session: {
            4: {
                currentUser: 4
            }
    }
    ui: {
        modalOpen: true
    }

    errors: {
            userErrors: ["password cannot be less than 6 characters"],
            sessionErrors: ["email/username not found "], 
            paymentErrors: ["credit card number cannot be blank"], 
            addressErrors: ["city field cannot be empty"]
    }
}
```