# Sample State
```
{
    entities: {
        users: {
            5: {
                id: 5,
                email: "janedoe@monkey.com",
                screen_name: "jane2312",
                name: "Jane Doe",
                joined: "March 2020"
            },
            26: {
                id: 26,
                email: "bobdole@yahoot.com",
                screen_name: "dole1960",
                name: "Bob Dole",
                joined: "October 2021"
            },
            38: {
                id: 38,
                email: "shleb@bep.com",
                screen_name: "lgator12",
                name: "Luis Gutierrez",
                joined: "November 2019"
            }
        },
        properties: {
            2: {
                id: 2,
                user_id: 38,
                address: "4321 Mulberry Ln, Austin TX 12345",
                price: 650000,
                bedrooms: 3,
                bathrooms: 2,
                square_feet: 1450,
                lot_size: 3570,
                year_built: 1989,
                type: "house",
                has_basement: true,
                num_stories: 2,
                parking_spots: 3,
                heating: "Contact Manager",
                cooling: "Contact Manager",
                hoa_fee: 0,
                for_sale: true,
                for_rent: false,
                agent_listing: false,
                description: "An enchanting getaway just 10 minutes away from heart of Downtown Austin.",
                saved: false,
                saves: 12,
                time_on_willow: "40 days"
            },
            16: {
                id: 16,
                user_id: 26,
                address: "6 Richguy Pl, San Francisco CA 96969",
                price: 31500000,
                bedrooms: 7,
                bathrooms: 5,
                square_feet: 2160,
                lot_size: 2540,
                year_built: 1912,
                type: "house",
                has_basement: true,
                num_stories: 4,
                parking_spots: 4,
                heating: "Contact Manager",
                cooling: "Contact Manager",
                hoa_fee: 1500,
                for_sale: true,
                for_rent: false,
                agent_listing: true,
                description: "Possible the worst deal in real estate history!",
                saved: true,
                saves: 304,
                time_on_willow: "12 days"
            },
        },
        searches: {
            7: {
                user_id: 5,
                for_sale: true,
                for_rent: false,
                sold: false,
                price_min: 300000,
                price_max: 650000,
                bedrooms: 3,
                bathrooms: 2,
                home_type: "apartment",
                max_hoa: 500,
                parking_spots: 1,
                square_feet: 1450,
                lot_size: 2000,
                year_built: 1950,
                has_basement: true,
                num_stories: 2,
            }
            21: {
                user_id: 38,
                for_sale: false,
                for_rent: true,
                sold: false,
                price_min: 1500,
                price_max: 2500,
                bedrooms: 2,
                bathrooms: 1,
                home_type: "apartment",
                max_hoa: 500,
                parking_spots: 1,
                square_feet: 1100,
                lot_size: 1100,
                year_built: 1990,
                has_basement: false,
                num_stories: 1,
            }
        },
        saved_homes: {
            8: {
                user_id: 26,
                property_id: 2
            }
            18: {
                user_id: 26,
                property_id: 16
            }
        },
        saved_searches: {
            4: {
                user_id: 26,
                search_id: 7
            }
            43: {
                user_id: 26,
                search_id: 21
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