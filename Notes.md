### Responsibility Assignment 
Certain people play certain roles in every event based upon their previous successful handling of the same role in previous events.
We identify their skills and then assign similar roles to them in the next events.
We identify their capabilities and assign them certain responsibilities.


### Order
The Order is an agreement between parties.
For example, if a company ABC is selling a product XYZ on a marketplace, then the seller and the marketplace are static here but the buyer becomes the variable as there will be many buyers for the same product by the same company on the same marketplace.

Fulfillment is the process of fulfilling the order to the customer.

Service Level Agreement(SLA) is the number of days promised order will be delivered.


### Frameworks

OFBiz is a business automation process. It helps businesses automate their processes.

### Party
A customer can be a party, a vendor can be a party, a marketplace can be a party and a fulfillment /courier company can be a party.

Every party plays an important role in a certain context.

Many to many relationships are context-based. Relationships change with the moment/time.

We need to be aware of the period for many to many relationships. Database designing plays a critical role here.

Party is the main table. Role is time-sensitive, roles can change with time.


### Party Contact Mech 

- Immutability

Some content for a party is immutable. Like contact mechanism, a party can have multiple contactmechs. A person can have multiple addresses where they might want to get their stuff delivered.
**Some content is immutable because of historical purposes, to keep a record of changes.**

contactmech can be shared between people, here comes in many to many relationships.

Contact mech can have different purposes, here comes in the contact mech purpose, like phonePrimary, emailPrimary, postalPrimary, etc. 



















