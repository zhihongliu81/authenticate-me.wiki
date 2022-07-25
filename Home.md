Welcome to the meetup-clone wiki!

Database Schema:
![meetup-database-schema](https://user-images.githubusercontent.com/102339574/180578145-0a692809-aa2d-4dde-bab4-78c151c80f5e.png)



Redux State Shape:

store = 

{
    session: {
           user: {},
           groups: {},
          },

    events: {

        eventId: {

            eventData: {

                id,
                groupId,
                venueId,
                name,
                description,
                type,
                capacity,
                price,
                startDate,
                endDate,
                numAttending,
            },
            group: {
                id,
                name,
                private,
                city,
                state
            },
            venue: {
                id,
                address,
                city,
                state,
                lat,
                lng
            },
            images: [],
        optionalOrderedList: []
        },
    attendees: {
         eventId: {
           attendeeId: {
            id,
            firstName,
            lastName,
            Attendance: {
                status
            }
        }
    } ,
        optionalOrderedList: []
        },
    groups: {
        groupId: {
            id,
            organizerId,
            name,
            about,
            type,
            private,
            city,
            state,
            createdAt,
            updatedAt,
            numMembers,
            images: [],
            Organizer: {
                id,
                firstName,
                lastName
            }
        }
        events: {normalizedEventData},
        optionalOrderedList: []
        }
}



