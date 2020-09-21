
      users: {
            0: {
                id: 0,
                email: "demo@gmail.com",
                first_name: "Demo",
                last_name: "User",
                note_ids: "[0, 1]",   
                list_ids: "[2]",
                },
            1: {
                id: 1,
                email: "elizabethqdang@gmail.com",
                first_name: "Elizabeth",
                last_name: "Dang",
                note_ids: "[2, 3]",   
                list_ids: "[0, 1]",
                },
        },

        notes: {
            0: {
                id: 0,
                user_id: 0,
                title: "Note To Self",
                note: "1234"
                created_at: "",   
                updated_at: ""
                },
            1: {
                id: 1,
                user_id: ,   
                title: "are we there yet?",
                note: "i declare a thumb war",
                created_at: "",   
                updated_at: ""
                },
            2: {
                id: 2,
                user_id: 1,   
                title: "title can be blank?",
                note: "if note is filled out",
                created_at: "",   
                updated_at: ""
                },
            3: {
                id: 2,
                user_id: 1,   
                title: "if title is empty?",
                note: "note must be completed",
                created_at: "",   
                updated_at: ""
                },
            }
        },

        lists: {
            0: {
                id: 0,
                user_id: 1,   
                title: "bro",
                list_items: "",
                completed_items: "",
                created_at: "",   
                updated_at: ""
                },
            1: {
                id: 1,
                user_id: 1,   
                title: "",
                list_items: "",
                completed_items: "",
                created_at: "",   
                updated_at: ""
                },
            2: {
                id: 2,
                user_id: 0,   
                title: "",
                list_items: "",
                completed_items: "",
                created_at: "",   
                updated_at: ""
        },
}