# Okta Identity & Access Management Lab


I used an Okta Workforce Identity trial to practice assigning an application through a group, configuring authenticator enrollment, and tracing an admin role change in the System Log.

## Assigning an app through a group

I created a test user named Tony Stark and added him to the Employees group. I created a Payroll App bookmark that points to `example.com` and assigned it to Employees. The app’s Assignments tab showed Tony’s assignment type as **Group**.

The Payroll App was a bookmark. I used it to test how a user inherits an app assignment through group membership.

![Payroll bookmark assigned to the Employees group](payroll-group-assignment.png)

## Reviewing sign-in and authenticator settings

I filtered the System Log for Tony and opened an earlier sign-in to see what Okta recorded. I found a successful login to the Okta Dashboard and an allowed sign-on policy evaluation.

![Test user sign-in and policy evaluation in the Okta System Log](user-sign-in-log.png)

I also updated the default authenticator enrollment policy to require Okta Verify and a FIDO2 WebAuthn passkey alongside the existing password requirement. The sign-in above happened before this change, so I used it as a baseline.

![Required authenticators in the default enrollment policy](authenticator-enrollment-policy.png)

## Auditing an admin role change

I assigned the Super Administrator role directly to Tony in my trial tenant and confirmed the assignment on his profile. I then signed in as Tony and opened the Admin Console.

![Super Administrator role shown on the test user’s profile](super-admin-assignment.png)

I used this filter in the Okta System Log to find the admin subscriptions update I had observed.

```text
eventType eq "user.account.subscriptions.update"
```

The search returned two events. I identified Tony’s event by checking who made the change, who it affected, and when it happened. At 1:21:01 p.m. Eastern, Okta also recorded an allowed protected action for assigning or revoking the Super Administrator role and a successful assignment to the Okta Admin Console app. I checked those entries against the role shown on Tony’s profile.

![Expanded admin change event and related System Log entries](admin-change-audit-log.png)
