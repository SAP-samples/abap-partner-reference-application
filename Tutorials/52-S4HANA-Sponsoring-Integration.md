# Enhance the Application with SAP S/4HANA Cloud Public Edition Sponsoring Data

Imagine enhancing your Music Festival Manager application with information from an external system. For instance, you might reference a sales order from SAP S/4HANA Cloud Public Edition that includes the sponsoring of a music festival event.

This tutorial describes how to enhance your **Music Festival Manager** application with sponsoring information from SAP S/4HANA Cloud Public Edition. By linking sales orders and business partner data from SAP S/4HANA Cloud Public Edition to your music festivals, you can track sponsorship details and navigate directly to the source system.

This sponsoring scenario is designed to work with the [SAP S/4HANA Cloud Public Edition Cross-Stack Partner Reference Extension](https://github.com/SAP-samples/cross-stack-partner-reference-extension). In this cross-stack integration:

1. A sales representative creates a sales order in SAP S/4HANA Cloud Public Edition for a sponsoring partner (customer) who wants to sponsor a music festival event.
2. The SAP S/4HANA Cloud on-stack add-on extension calls the Music Festival API (exposed in [Exposing OData V4 API for External Consumption](./51-Develop-OData-V4-API-Service.md)) to link the sales order to the music festival event.
3. The Music Festival Manager UI displays the sponsoring information, allowing the event manager to navigate back to review the sales order in SAP S/4HANA Cloud Public Edition.

The cross-stack Partner Reference Extension demonstrates building extensions on SAP S/4HANA Cloud Public Edition that integrate with side-by-side SAP BTP applications. The current implementation of cross-stack partner reference extension shows the integration with the CAP Partner Reference Application - **Poetry Slam Manager**. The general principles and concepts remain the same and apply equally to integration with **Music Festival Manager**. For more details on the integration setup required on SAP S/4HANA Cloud Public Edition, see [Integrate the Application with SAP S/4HANA Cloud Public Edition](./40-Integration-with-S4-Public-Cloud.md).

## SAP S/4HANA Cloud Cross-Stack Integration Architecture

The following diagram illustrates how the SAP BTP ABAP system interacts with SAP S/4HANA Cloud Public Edition in this sponsoring integration scenario:

<p align="center">
    <img src="./images/52_S4HANA_Sponsoring_Integration.png" alt="Architecture diagram showing cross-stack integration flow between SAP S/4HANA Cloud Public Edition and SAP BTP ABAP environment for sponsoring scenario" width="50%">
</p>

Flow:

1. A **sales representative** in SAP S/4HANA Cloud Public Edition creates a sales order for a sponsoring partner (customer) who wants to sponsor a music festival event.
2. The sales representative executes the **Assign Music Festival** action within the SAP S/4HANA Cloud on-stack add-on to link the music festival to the sales order.
3. The add-on calls the **Music Festival API** to update the music festival with sales order and sponsoring partner details.
4. An **event manager** using the **Music Festival Manager** application views the sponsoring data.
5. The event manager can navigate back to SAP S/4HANA Cloud Public Edition from the **Music Festival Manager** application to review the sales order details.

---

## What You Are Building

In this tutorial, you extend the **Music Festival Manager** application to support the sponsoring scenario by:

- Setting up secure integration between SAP S/4HANA Cloud Public Edition and SAP BTP ABAP environment.
- Extending the Music Festival business object with sponsoring fields to store sales order and business partner information.
- Exposing the Music Festival OData V4 API to receive sponsoring updates from the SAP S/4HANA Cloud on-stack add-on.
- Creating virtual elements for dynamic URL construction to enable navigation back to SAP S/4HANA Cloud Public Edition.
- Configuring a communication system for hostname lookup.
- Adding a conditionally visible **Sponsoring Data** section to the **Music Festival Manager** application to display sponsoring partner information.

---

## Prerequisites

Before starting this tutorial, ensure you have completed the following:

- [Exposing OData V4 API for External Consumption](./51-Develop-OData-V4-API-Service.md): Enables external systems to modify music festival data programmatically through an OData API
- [Integrate the Application with SAP S/4HANA Cloud Public Edition](./40-Integration-with-S4-Public-Cloud.md): Sets up the integration framework between SAP BTP ABAP environment and SAP S/4HANA Cloud Public Edition
- Access to an SAP S/4HANA Cloud Public Edition system for integration and navigation

---

## Integration Setup

To enable secure communication and data exchange between **SAP S/4HANA Cloud Public Edition** and the **Music Festival Manager** application running on **SAP BTP ABAP environment**, complete the integration setup described in the integration tutorial.

For this sponsoring scenario, you need to configure:

- **Outbound communication**: Enables the **Music Festival Manager** app to consume SAP S/4HANA Cloud APIs
- **Inbound communication**: Allows SAP S/4HANA Cloud extensions to call the Music Festival API to update sponsoring data
- **Front-end integration** (optional): Enables UI navigation from the **Music Festival Manager** app to SAP S/4HANA Cloud Public Edition with single sign-on

---

### Integration Steps

Complete the integration setup by following the tutorial: [Integrate the SAP BTP Application with SAP S/4HANA Cloud Public Edition](./40-Integration-with-S4-Public-Cloud.md).

This tutorial covers all necessary steps:

### Step 1: Consume SAP S/4HANA Cloud Public Edition OData APIs

For detailed steps, see [Consume SAP S/4HANA Cloud Public Edition OData APIs](./40-Integration-with-S4-Public-Cloud.md#consume-sap-s4hana-cloud-public-edition-odata-apis).

- [Import SAP S/4HANA Cloud Public Edition OData Services](./40-Integration-with-S4-Public-Cloud.md#import-sap-s4hana-cloud-public-edition-odata-services)
- Download metadata files (.edmx files) from API specification
- Set up service consumption model in SAP BTP ABAP environment
- Create outbound service with HTTP Service type

### Step 2: Authentication

For detailed steps, see [Authentication](./40-Integration-with-S4-Public-Cloud.md#authentication).

- [Basic Authentication](./40-Integration-with-S4-Public-Cloud.md#basic-authentication) setup
- [OAuth 2.0 Based Authentication](./40-Integration-with-S4-Public-Cloud.md#oauth-20-based-authentication) (recommended for enhanced security)

### Step 3: Outbound Communication Setup in SAP BTP ABAP Environment

For detailed steps, see [Outbound Communication Setup in SAP BTP ABAP Environment](./40-Integration-with-S4-Public-Cloud.md#outbound-communication-setup-in-sap-btp-application).

- Create communication scenario
- Create communication user
- Create communication system pointing to SAP S/4HANA Cloud Public Edition
- Create communication arrangement

### Step 4: Inbound Communication Setup in SAP S/4HANA Cloud Public Edition

For detailed steps, see [Inbound Communication Setup in SAP S/4HANA Cloud Public Edition](./40-Integration-with-S4-Public-Cloud.md#inbound-communication-setup-in-sap-s4hana-cloud-public-edition).

- Create communication user
- Create communication system pointing to SAP BTP ABAP environment
- Create communication arrangement for the appropriate scenario

### Step 5: Front-End Integration (Optional - For UI Navigation)

For detailed steps, see [Front-End Integration](./40-Integration-with-S4-Public-Cloud.md#front-end-integration).

- [Configure SAML 2.0 Trust](./40-Integration-with-S4-Public-Cloud.md#configuring-trust-using-saml-20) for single sign-on
- Set up navigation from SAP BTP ABAP application to SAP S/4HANA Cloud Public Edition

For the sponsoring scenario specifically, ensure you:

- Complete both **outbound** (step 3) and **inbound** (step 4) communication setup
- Note the service URLs from the communication arrangements (needed for API calls in step 14)
- If enabling UI navigation, complete the SAML 2.0 trust configuration (step 5)

---

### Step 6: Create Communication System for Host Name (Optional - For UI Navigation)

If you plan to enable UI navigation from the **Music Festival Manager** app to SAP S/4HANA Cloud Public Edition sales orders, create an additional communication system to store the SAP S/4HANA Cloud host name for URL construction.

**In SAP BTP ABAP environment:**

1. Open the *Communication Systems* app in SAP Fiori launchpad.
2. Choose *New* and enter:
   - *System ID*: `ZPRA_MF_S4HC`
   - *System Name*: SAP S/4HANA Cloud System
3. Choose *Create*.
4. Under *Technical Data*:
   - *Host Name*: Enter your SAP S/4HANA Cloud Public Edition host name (without `https://`)
   - Example: `<tenant-id>.s4hana.ondemand.com`
5. Choose *Save*.

> **Note:** This communication system is used by the virtual element calculation class `ZCL_PRA_MF_CALC_MF_ELEMENTS` to construct navigation URLs to sales orders in SAP S/4HANA Cloud Public Edition.

---

With the integration setup completed, your cross-stack configuration supports seamless communication between SAP S/4HANA Cloud Public Edition and the **Music Festival Manager** application. You can now proceed with the technical implementation to extend the application with sponsoring data fields.

---

## Technical Implementation

The following steps describe how to extend the **Music Festival Manager** application to support sponsoring data integration.

---

### Step 7: Create Data Elements for Sponsoring Fields

Create data elements for the new sponsoring fields as described in the following table:

| Data Element | Type | Length | Description |
|:-------------|:-----|:-------|:------------|
| ZPRA_MF_SALES_ORDER_ID | CHAR | 10 | Sales Order ID |
| ZPRA_MF_BUSINESS_PARTNER_ID | CHAR | 10 | Business Partner ID |
| ZPRA_MF_BUSINESS_PARTNER_NAME | CHAR | 80 | Business Partner Name |

Follow the steps as described in [Creating Data Elements](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/creating-data-elements).

---

### Step 8: Add Sponsoring Fields to Database Table

Extend your database table to include fields for integration with SAP S/4HANA Cloud Public Edition, such as sales order and business partner information.

1. In ADT, open your database table named `ZPRA_MF_A_MF`.
2. Update the table definition to include the sponsoring fields (sales_order_id, business_partner_id, and business_partner_name):

```cds
@EndUserText.label : 'Music festivals data'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zpra_mf_a_mf {

   key client            : abap.clnt not null;
   key uuid              : sysuuid_x16 not null;
   id                    : zpra_mf_music_festival_id not null;
   title                 : zpra_mf_title;
   description           : zpra_mf_description;
   event_date_time       : zpra_mf_date_time;
   max_visitors_number   : zpra_mf_max_visitors_number;
   free_visitor_seats    : zpra_mf_free_visitor_seats;
   visitors_fee_amount   : zpra_mf_price;
   visitors_fee_currency : zpra_mf_currency_code;
   status                : zpra_mf_music_fest_status_code;
   created_by            : abp_creation_user;
   created_at            : abp_creation_utcl;
   last_changed_at       : abp_lastchange_utcl;
   local_last_changed_at : abp_lastchange_utcl;
   last_changed_by       : abp_lastchange_user;
   project_id            : abap.char(24);
   sales_order_id        : zpra_mf_sales_order_id;
   business_partner_id   : zpra_mf_business_partner_id;
   business_partner_name : zpra_mf_business_partner_name;

}
```

3. Save and activate the table.
4. Regenerate the draft table `ZPRA_MF_D_MF` and ensure it is saved and activated in the system.

---

### Step 9: Add Sponsoring Fields to Base CDS View

Update the base CDS view (under *Data Definition*) named `ZPRA_MF_R_MUSICFESTIVAL` to include the new sponsoring fields.

1. In ADT, open `ZPRA_MF_R_MUSICFESTIVAL`.
2. Add the following fields to the view after `project_id`.

```cds
sales_order_id        as SalesOrderId,
business_partner_id   as BusinessPartnerId,
business_partner_name as BusinessPartnerName,
```

3. Save and activate your changes.

---

### Step 10: Add Sponsoring Fields to Behavior Definition

Update the *Behavior Definition* named `ZPRA_MF_R_MUSICFESTIVAL` to include the new sponsoring fields.

1. In ADT, open `ZPRA_MF_R_MUSICFESTIVAL`.
2. Add the following fields to the view after `local_last_changed_at`.

```cds
mapping for zpra_mf_a_mf corresponding extensible
    {
      Uuid                = uuid;
      ID                  = id;
      Title               = title;
      Description         = description;
      EventDateTime       = event_date_time;
      MaxVisitorsNumber   = max_visitors_number;
      FreeVisitorSeats    = free_visitor_seats;
      VisitorsFeeAmount   = visitors_fee_amount;
      VisitorsFeeCurrency = visitors_fee_currency;
      Status              = status;
      CreatedBy           = created_by;
      CreatedAt           = created_at;
      LastChangedAt       = last_changed_at;
      LastChangedBy       = last_changed_by;
      LocalLastChangedAt  = local_last_changed_at;
      SalesOrderId        = sales_order_id;
      BusinessPartnerId   = business_partner_id;
      BusinessPartnerName = business_partner_name;
    }
```

3. Save and activate your changes.

---

### Step 11: Add Sponsoring Fields to API Projection

Update the API projection view named `ZPRA_MF_C_MUSICFESTIVAL_API` to expose the sponsoring fields for external consumption.

1. In ADT, open `ZPRA_MF_C_MUSICFESTIVAL_API`.
2. Add the following fields to enable external systems to read and update sponsoring data:

```cds
SalesOrderId,
BusinessPartnerId,
BusinessPartnerName,
```

3. Save and activate your changes.

These fields allow external systems (like SAP S/4HANA Cloud Public Edition) to update music festivals with sponsoring information through the API.

---

### Step 12: Configure UI Projection Virtual Elements for Navigation and Field Visibility Control (Optional)

> **Note:** See the Important Note at the beginning of this tutorial for UI code availability. The virtual elements use the communication system `ZPRA_MF_S4HC` created in step 6 to construct the sales order URL.

The `ZPRA_MF_C_MUSICFESTIVALTP` UI projection view needs virtual elements to enable:

- **SalesOrderUrl**: Constructs a clickable URL to navigate to the sales order in SAP S/4HANA Cloud Public Edition
- **HideSponsoringData**: Controls visibility of the sponsoring section (hides when no sales order is linked)

#### 12.1 Update the UI Projection CDS View

1. In ADT, open your UI projection CDS view named `ZPRA_MF_C_MUSICFESTIVALTP`.
2. Add the sponsoring fields and virtual elements:

```cds
@Consumption.semanticObject: 'SalesOrder'
@Consumption.semanticObjectMapping.element: 'SalesOrder'
SalesOrderId,

@ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_PRA_MF_CALC_MF_ELEMENTS'
@UI.hidden: true
virtual SalesOrderUrl : abap.string(256),

@ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_PRA_MF_CALC_MF_ELEMENTS'
@UI.hidden: true
virtual HideSponsoringData : abap_boolean,

BusinessPartnerId,
BusinessPartnerName,
```

3. Save and activate your changes.

#### 12.2 How Virtual Elements Are Calculated

The virtual elements `SalesOrderUrl` and `HideSponsoringData` are calculated by the [ZCL_PRA_MF_CALC_MF_ELEMENTS](../objects/CLAS/ZCL_PRA_MF_CALC_MF_ELEMENTS/) class. The calculation logic works as follows:

- **SalesOrderUrl**: The URL is constructed by fetching the host name from the `ZPRA_MF_S4HC` communication system using the `get_host_from_comm_system` method and appending the SAP Fiori launchpad path. Alternatively, if configured as described in [Integrate the SAP BTP Application with SAP S/4HANA Cloud Public Edition](./40-Integration-with-S4-Public-Cloud.md), the host name is retrieved from the communication arrangement using the `get_host_from_comm_arrangement` method.

- **HideSponsoringData**: Returns `abap_true` when `SalesOrderId` is empty (to hide the sponsoring section), and `abap_false` when a sales order is linked (to show the sponsoring section)

---

### Step 13: Add Sponsoring Data UI Section (Optional)

> **Note:** See the Important Note at the beginning of this tutorial for UI code availability.

Create a new UI facet to display the sponsoring data in the Music Festival object page.

#### 13.1 Update the Metadata Extension

1. Open the metadata extension for your UI projection view.
2. Add a new facet for Sponsoring Data:

```cds
@UI.facet: [
  {
    id: 'SponsoringData',
    type: #FIELDGROUP_REFERENCE,
    label: 'Sponsoring Data',
    targetQualifier: 'SponsoringData',
    hidden: #(HideSponsoringData)
  }
]

@UI.fieldGroup: [{ qualifier: 'SponsoringData', position: 10, type: #WITH_URL, url: 'SalesOrderUrl' }]
SalesOrderId;

@UI.fieldGroup: [{ qualifier: 'SponsoringData', position: 20 }]
BusinessPartnerId;

@UI.fieldGroup: [{ qualifier: 'SponsoringData', position: 30 }]
BusinessPartnerName;
```

3. Save and activate your changes.

#### 13.2 Key Features

- **Conditional Visibility**: The `hidden: #(HideSponsoringData)` annotation hides the sponsoring section when no sales order is linked.
- **Clickable Sales Order ID**: The `#WITH_URL` type enables navigation to the sales order in SAP S/4HANA Cloud Public Edition.

---

### Step 14: Test the Integration

This section describes how to test the complete sponsoring integration scenario.

#### 14.1 Verify API Accessibility

Before testing with actual data, verify that the Music Festival API is accessible from SAP S/4HANA Cloud Public Edition.

1. From your SAP S/4HANA Cloud Public Edition system, test the API endpoint using the service URL from the communication arrangement created in step 4.
2. Use a tool like Postman or the SAP Gateway Client to send a test request.
3. Verify that you receive a successful response (HTTP 200) with the list of music festivals.

Example test request (using Basic Authentication for simplicity; substitute with OAuth 2.0 bearer token if you configured OAuth in step 2):

```http
GET {{baseUrl}}/MusicFestival
Authorization: Basic <base64-encoded-credentials>
```

> **Note on Authentication:** The test examples in this section use Basic Authentication for brevity. If you configured OAuth 2.0 in step 2, replace the `Authorization: Basic` header with `Authorization: Bearer <access-token>`. For detailed instructions on obtaining the OAuth 2.0 access token and testing with OAuth 2.0, see [Test API with OAuth 2.0 Principal Propagation](./51-Develop-OData-V4-API-Service.md#step-13-test-api-with-oauth-20-principal-propagation-optional) in the prerequisite tutorial.

#### 14.2 Test API Update with Sponsoring Data

Test updating a music festival with sponsoring information through the API.

1. **Obtain a CSRF token** by sending a GET or READ request with the `x-csrf-token: fetch` header:

```http
GET {{baseUrl}}/MusicFestival
Authorization: Basic <base64-encoded-credentials>
x-csrf-token: fetch
```

The response includes an `x-csrf-token` header with the token value. Use this token in the following PATCH request.

2. Select an existing music festival (note its UUID).

3. Send a PATCH request to update the sponsoring fields:

```http
PATCH {{baseUrl}}/MusicFestival({{uuid}})
Authorization: Basic <base64-encoded-credentials>
Content-Type: application/json
x-csrf-token: <csrf-token>

{
  "SalesOrderId": "1000000001",
  "BusinessPartnerId": "10000001",
  "BusinessPartnerName": "ACME Corporation"
}
```

4. Verify the response indicates success (HTTP 200 or 204).

5. Send a GET request to verify the data was updated:

```http
GET {{baseUrl}}/MusicFestival({{uuid}})
Authorization: Basic <base64-encoded-credentials>
```

6. Confirm that the `SalesOrderId`, `BusinessPartnerId`, and `BusinessPartnerName` fields contain the updated values.

#### 14.3 Test UI Display (Optional)

Test the UI display of sponsoring data:

1. **Activate all changes** in ADT.

2. **Clear browser cache** and refresh the SAP Fiori launchpad.

3. **Open the Music Festival Manager** application.

4. **Navigate to a festival with sponsoring data**:
   - Select a music festival that has `SalesOrderId` populated (updated in step 14.2)
   - The **Sponsoring Data** section should be visible on the object page

5. **Verify the displayed information**:
   - The sales order ID is displayed as a clickable link.
   - The Business Partner ID and Name are displayed.
   - All fields show the correct values.

6. **Navigate to an empty festival**:
   - Select a music festival that **does not** have `SalesOrderId` populated
   - The **Sponsoring Data** section is hidden (not visible on the object page)

#### 14.4 Test UI Navigation (Optional)

> **Note:** This test requires completing step 6 (creating the communication system for host name lookup) and completing the [SAML 2.0 trust configuration](./40-Integration-with-S4-Public-Cloud.md#configuring-trust-using-saml-20) from step 5.

Test the navigation from the **Music Festival Manager** app to SAP S/4HANA Cloud Public Edition:

1. **Ensure prerequisites are met**:
   - Communication system `ZPRA_MF_S4HC` is created with the correct SAP S/4HANA Cloud hostname
   - SAML 2.0 trust is configured between the systems
   - You are logged in with the correct custom identity provider

2. **Open a festival with sponsoring data**:
   - Navigate to a music festival with `SalesOrderId` populated
   - Locate the **Sponsoring Data** section

3. **Click on the sales order ID**:
   - The sales order ID is displayed as a clickable link
   - Click on the link

4. **Verify navigation**:
   - You are navigated to SAP S/4HANA Cloud Public Edition
   - The sales order details page opens in SAP S/4HANA Cloud Public Edition
   - Single sign-on works (no additional login required)
   - Verify that the correct sales order is displayed

#### 14.5 Test End-to-End Integration (Optional)

For a complete end-to-end test with the cross-stack Partner Reference Extension, follow these steps:

1. **Deploy the SAP S/4HANA Cloud extension** from the [Cross-Stack Partner Reference Extension](https://github.com/SAP-samples/cross-stack-partner-reference-extension) repository.

   > **Note:** You need to adapt the extension to integrate with the **Music Festival Manager** application instead of the **Poetry Slam Manager** application.

2. **Create a sales order in SAP S/4HANA Cloud Public Edition** using the extension for sponsoring a music festival.

3. **Verify automatic API call**:
   - The SAP S/4HANA Cloud extension automatically calls the Music Festival API
   - The music festival is updated with sales order details

4. **Check the Music Festival UI**:
   - Open the **Music Festival Manager** application
   - Navigate to the updated festival
   - Verify that the **Sponsoring Data** section appears with the correct information

5. **Test round-trip navigation**:
   - From the **Music Festival Manager** app, click on the sales order ID
   - Verify you are navigated to the correct sales order in SAP S/4HANA Cloud Public Edition
   - Verify SSO works without additional login

---

### Troubleshooting

#### API returns 401 Unauthorized

- Verify the communication user credentials in the communication arrangement
- Check that the communication user has the necessary authorizations
- Ensure Basic Authentication or OAuth 2.0 is correctly configured

#### API returns 403 Forbidden

- Verify that the service definition is published and exposed
- Check that the business user has the required business roles
- For OAuth 2.0: Verify that the business catalogs are assigned

#### Sales Order link not working

- Verify that the communication system `ZPRA_MF_S4HC` exists with the correct host name.
- Check that the virtual element calculation class retrieves the host name correctly.
- Verify that SAML 2.0 trust is configured.
- Ensure you are logged in with the correct custom identity provider.

#### Navigation redirects to login page

- SAML 2.0 trust may not be configured correctly.
- Verify that you're using the correct custom IDP linked to the SAP S/4HANA Cloud IAS tenant.
- Check that the SAP Cloud Identity tenant is correctly configured.

---

## Summary

In this tutorial, you have learned how to integrate SAP S/4HANA Cloud Public Edition with the **Music Festival Manager** application on SAP BTP ABAP environment to support a sponsoring scenario.

This integration enables a seamless cross-stack sponsoring scenario where a sales representative in SAP S/4HANA Cloud Public Edition can create sales orders for sponsoring partners and link them to music festival events through the Music Festival OData V4 API. Event managers using the **Music Festival Manager** application can view the sponsoring information and navigate back to SAP S/4HANA Cloud Public Edition to review complete sales order details with single sign-on.
