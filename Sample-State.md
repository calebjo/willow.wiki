# Sample State
```
{
    entities: {
        users: {
            5: {
                id: 5,
                email: "janedoe@monkey.com",
                screenName: "jane2312",
                name: "Jane Doe",
                joined: "March 2020"
            },
            26: {
                id: 26,
                email: "bobdole@yahoot.com",
                screenName: "dole1960",
                name: "Bob Dole",
                joined: "October 2021"
            },
            38: {
                id: 38,
                email: "shleb@bep.com",
                screenName: "lgator12",
                name: "Luis Gutierrez",
                joined: "November 2019"
            }
        },
        properties: {
            2: {
                id: 2,
                userId: 38,
                address: "4321 Mulberry Ln, Austin TX 12345",
                price: 650000,
                bedrooms: 3,
                bathrooms: 2,
                squareFeet: 1450,
                lotSize: 3570,
                yearBuilt: 1989,
                type: "house",
                hasBasement: true,
                numStories: 2,
                parkingSpots: 3,
                heating: "Contact Manager",
                cooling: "Contact Manager",
                hoaFee: 0,
                forSale: true,
                forRent: false,
                agentListing: false,
                description: "An enchanting getaway just 10 minutes away from heart of Downtown Austin.",
                saved: false,
                saves: 12,
                timeOnWillow: "40 days"
            },
            16: {
                id: 16,
                userId: 26,
                address: "6 Richguy Pl, San Francisco CA 96969",
                price: 31500000,
                bedrooms: 7,
                bathrooms: 5,
                squareFeet: 2160,
                lotSize: 2540,
                yearBuilt: 1912,
                type: "house",
                hasBasement: true,
                numStories: 4,
                parkingSpots: 4,
                heating: "Contact Manager",
                cooling: "Contact Manager",
                hoaFee: 1500,
                forSale: true,
                forRent: false,
                agentListing: true,
                description: "Possible the worst deal in real estate history!",
                saved: true,
                saves: 304,
                timeOnWillow: "12 days"
            },
        },
        searches: {
            7: {
                userId: 5,
                forSale: true,
                forRent: false,
                sold: false,
                priceMin: 300000,
                priceMax: 650000,
                bedrooms: 3,
                bathrooms: 2,
                homeType: "apartment",
                maxHoa: 500,
                parkingSpots: 1,
                squareFeet: 1450,
                lotSize: 2000,
                yearBuilt: 1950,
                hasBasement: true,
                numStories: 2,
            }
            21: {
                userId: 38,
                forSale: false,
                forRent: true,
                sold: false,
                priceMin: 1500,
                priceMax: 2500,
                bedrooms: 2,
                bathrooms: 1,
                homeType: "apartment",
                maxHoa: 500,
                parkingSpots: 1,
                squareFeet: 1100,
                lotSize: 1100,
                yearBuilt: 1990,
                hasBasement: false,
                numStories: 1,
            }
        },
        savedHomes: {
            8: {
                userId: 26,
                propertyId: 2
            }
            18: {
                userId: 26,
                propertyId: 16
            }
        },
        savedSearches: {
            4: {
                userId: 26,
                searchId: 7
            }
            43: {
                userId: 26,
                searchId: 21
            }
        },
    }
    ui: {
        loading: false,
        modal: false
    }
    session: {
        currentUserId: 26,
        currentSaves: [2, 16]
    }
    errors: {
        login: ["Sorry, it looks like there was an error."],
        search: ["Field must not be empty"]
    }
}
```