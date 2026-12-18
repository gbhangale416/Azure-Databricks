I found the issue in your latest logs. Your FHIR Server is now running, but the **FHIR Metadata (**`/metadata`**) request is failing because the Security Provider is receiving a null Authority value**.

## **1. Exact error**

Your screenshot shows:

```
InternalServerError

System.ArgumentNullException:
Value cannot be null.
(Parameter 'Authority')

at Microsoft.Health.Fhir.Api.Features.Security.SecurityProvider..ctor(...)
```

The failure occurs when the FHIR Server generates its CapabilityStatement.

This is different from the previous SQL connection-string error. Your SQL-related background services are now executing, so we should focus on the security configuration.

## **2. Fix through Azure Portal – no App Registration required**

We can try supplying a valid OpenID Connect Authority URL while keeping FHIR authentication disabled.

A Microsoft Entra tenant Authority URL does not require you to register a new application.

Open:

**Azure Portal → App Services → Your FHIR App Service → Settings → Environment variables → App settings**

Add the following setting:

| Name                                              | Value                                                |
| ------------------------------------------------- | ---------------------------------------------------- |
| `FhirServer__Security__Authentication__Authority` | `https://login.microsoftonline.com/<TENANT-ID>/v2.0` |

Replace `<TENANT-ID>` with your existing Microsoft Entra tenant ID.

For this configuration, do not create an application registration or client secret.

Keep the existing setting:

| Name                            | Value   |
| ------------------------------- | ------- |
| `FhirServer__Security__Enabled` | `false` |

Do not enable security.

## **3. Verify the complete security settings**

Your App Service settings should now look like this:

| Application setting                                 | Value                                                |
| --------------------------------------------------- | ---------------------------------------------------- |
| `FhirServer__Security__Enabled`                     | `false`                                              |
| `FhirServer__Security__Authentication__Authority`   | `https://login.microsoftonline.com/<TENANT-ID>/v2.0` |
| `DataStore`                                         | `SqlServer`                                          |
| `SqlServer__ConnectionString`                       | Existing SQL connection string                       |
| `SqlServer__Initialize`                             | `true`                                               |
| `SqlServer__AllowDatabaseCreation`                  | `true`                                               |
| `SqlServer__SchemaOptions__AutomaticUpdatesEnabled` | `true`                                               |

You do not need to configure an Audience for this authentication-disabled test.

## **4. Save and restart**

1. Select **Apply**.
2. Confirm the configuration changes.
3. Navigate to App Service → Overview.
4. Select Restart.
5. Open Monitoring → Log stream.
6. Wait for application startup.

## **5. Test the Authority URL**

Before restarting, you can validate the Authority URL in your browser:

```
https://login.microsoftonline.com/<TENANT-ID>/v2.0/.well-known/openid-configuration
```

It should return OpenID Connect configuration JSON.

## **6. Test FHIR metadata again**

```
GET https://<APP-NAME>.azurewebsites.net/metadata
```

Expected response:

HTTP 200 OK

A FHIR R4 CapabilityStatement should be returned.

**Important:** This is a workaround to test the Authority initialization failure, not a requirement to register an Entra application. FHIR API authentication remains disabled. The endpoint is still publicly accessible without a Bearer token, so use synthetic data only.

The Microsoft Docker sample documents authentication-disabled operation, while the self-hosted server's authentication configuration defines Authority as the identity provider URL.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+2



**Please make this one change first:** Add `FhirServer__Security__Authentication__Authority`, keep `FhirServer__Security__Enabled=false`, restart, and share the new `/metadata` response or logs.
