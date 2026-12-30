# Implemented Features

## US-01: Client sign up with phone and email
As a client, I want to sign up using my phone number and email, so that I can start planning my event.
Acceptance Criteria: OTP is 6 digits and works for 5 minutes only. Account becomes active after both OTP and email link are verified. Status: Implemented

## US-02: Login to role-based dashboard
As a user, I want to log in and go straight to my own dashboard, so that I only see what is related to my role.
Acceptance Criteria: Right password takes the user to their role's dashboard. After 5 wrong tries, the account is locked for 15 minutes. Status: Implemented

## US-03: Admin creates staff accounts
As an administrator, I want to make the accounts for coordinators and field agents myself, so that no outsider gets staff access.
Acceptance Criteria: Staff roles are not shown in the public sign-up form. New staff must change the temporary password on first login. Status: Implemented

## US-04: Vendor business registration
As a vendor, I want to register my business with my trade license and NID, so that I can apply to be listed.
Acceptance Criteria: Business name, category, service area, license and NID are required. Status shows "Pending Verification" after submitting. Status: Implemented

## US-05: Vendor package management
As a vendor, I want to add my packages with price and photos, so that clients know exactly what they will get.
Acceptance Criteria: A package has a name, price, item list and maximum 10 photos. Vendor can edit or hide a package anytime. Status: Implemented

## US-06: Field agent verification report
As a field agent, I want to see which vendors I have to visit and send my report from the app, so that the admin gets a real picture of the vendor.
Acceptance Criteria: Report includes license check, NID check, photos and remarks. For caterers, hygiene rating (1 to 5) is mandatory. Status: Implemented

## US-07: Admin approves or rejects vendors
As an administrator, I want to approve or reject vendors after reading the field report, so that fake vendors do not get in.
Acceptance Criteria: Approve button stays disabled until the field report is in. Reason is required for rejection and the vendor gets it by email. Status: Implemented

## US-08: Client creates an event
As a client, I want to create my event with its type, date, shift, venue, number of guests and budget, so that search and budget tracking are based on my event.
Acceptance Criteria: Past dates cannot be selected. Venue is picked from a map. Status: Implemented

## US-09: Search vendors near the venue
As a client, I want to find vendors near my venue and filter them, so that I don't have to call vendors one by one.
Acceptance Criteria: Only approved vendors who are free on that date and shift are shown. Distance from the venue is shown with each vendor. Status: Implemented

## US-12: Hold slot while client pays
As a client, I want the slot to be kept for me while I pay, so that someone else can't take it in the meantime.
Acceptance Criteria: Slot is held for 10 minutes once booking starts. If payment is not done within 10 minutes, the slot becomes free again. Status: Implemented

## US-13: Vendor accepts or rejects booking
As a vendor, I want to accept or reject booking requests, so that I only take orders I can handle.
Acceptance Criteria: Vendor gets a notification as soon as a request comes. If the vendor doesn't respond in 24 hours, the request is cancelled and the client gets full refund. Status: Implemented

## US-15: Pay advance by bKash, Nagad or card
As a client, I want to pay the advance by bKash, Nagad or card, so that my booking gets confirmed.
Acceptance Criteria: Money goes to the platform first, not directly to the vendor. Client gets a receipt by email. Status: Implemented

## US-16: Client confirms the service
As a client, I want to confirm after the vendor finishes the work, so that the vendor is paid only when the job is actually done.
Acceptance Criteria: Vendor gets the money only after the client confirms. If the client does nothing and has no complaint for 48 hours after the event, money is released automatically. Status: Implemented

## US-17: Vendor withdraws earnings
As a vendor, I want to withdraw my earnings to bKash, Nagad or bank, so that I get paid on time.
Acceptance Criteria: Every withdrawal needs an OTP. Money still on hold cannot be withdrawn. Status: Implemented

## US-18: Budget tracker
As a client, I want to see how much of my budget is already booked and paid, so that I don't spend more than I planned.
Acceptance Criteria: Spending is shown category-wise (food, decor, photo, makeup, venue). Warning shows up when bookings go over 90% of the budget. Status: Implemented

## US-19: Client files a complaint
As a client, I want to file a complaint or ask for a refund if a vendor doesn't deliver, so that I don't lose my money.
Acceptance Criteria: Complaint can be filed from the booking page up to 48 hours after the event. Held money is frozen until the complaint is solved. Status: Implemented

## US-21: Emergency vendor replacement
As an event coordinator, I want a list of backup vendors when someone cancels at the last moment, so that the event can still go on.
Acceptance Criteria: Works when a vendor cancels within 7 days of the event. List shows approved vendors of the same type who are free that day and within 10 km of the venue. Status: Implemented

## US-24: Vendor check-in at the venue
As a vendor, I want to check in when I reach the venue, so that the coordinator knows I'm there.
Acceptance Criteria: Check-in only works within 500 metres of the venue. Check-in time is saved. Status: Implemented

## US-25: Live vendor arrival tracker
As an event coordinator, I want to see live which vendors have reached, so that I can call the ones who are late.
Acceptance Criteria: Each vendor shows as Not Arrived, Arrived or Late. Vendor is marked Late if not checked in 15 minutes after their time. Status: Implemented

## US-26: Rate and review a vendor
As a client, I want to rate and review a vendor after my event, so that other people can choose better.
Acceptance Criteria: Only clients who completed a booking with that vendor can review. One review per booking; it can be edited for 7 days. Status: Implemented

## US-27: Admin reports on bookings and payments
As an administrator, I want reports on bookings, payments and vendors, so that I know how the platform is doing.
Acceptance Criteria: Reports can be filtered by date and category. Reports can be downloaded as PDF or CSV. Status: Implemented
