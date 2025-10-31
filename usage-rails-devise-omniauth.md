# Usage with Rails (and devise and omniauth)

The Rails gem install and code setup is out of scope, but I'm using this
against our [Spotlight][1] repo, so however it's set up is how you'd set up the
Rails side.

## Rails configuration

You'll need to configure the IDP key by copying the public cert from this
project and making it available to Rails. You also need to let Rails know its
entity id, and obviously the login URL. This service exposes the login at its
base URL + `/sso`.

In our case, we set things from environment variables, so in dev, our compose
override looks like this:

```yaml
  web:
    environment:
      SAML_IDP_CERT: '-----BEGIN CERTIFICATE-----
      MIIDBzCCAe+gAwIBAgIJAPr/Mrlc8EGhMA0GCSqGSIb3DQEBBQUAMBoxGDAWBgNV
      BAMMD3d3dy5leGFtcGxlLmNvbTAeFw0xNTEyMjgxOTE5NDVaFw0yNTEyMjUxOTE5
      NDVaMBoxGDAWBgNVBAMMD3d3dy5leGFtcGxlLmNvbTCCASIwDQYJKoZIhvcNAQEB
      BQADggEPADCCAQoCggEBANDoWzLos4LWxTn8Gyu2lEbl4WcelUbgLN5zYm4ron8A
      hs+rvcsu2zkdD/s6jdGJI8WqJKhYK2u61ygnXgAZqC6ggtFPnBpizcDzjgND2g+a
      ucSoUODHt67f0fQuAmupN/zp5MZysJ6IHLJnYLNpfJYk96lRz9ODnO1Mpqtr9PWx
      m+pz7nzq5F0vRepkgpcRxv6ufQBjlrFytccyEVdXrvFtkjXcnhVVNSR4kHuOOMS6
      D7pebSJ1mrCmshbD5SX1jXPBKFPAjozYX6PxqLxUx1Y4faFEf4MBBVcInyB4oURN
      B2s59hEEi2jq9izNE7EbEK6BY5sEhoCPl9m32zE6ljkCAwEAAaNQME4wHQYDVR0O
      BBYEFB9ZklC1Ork2zl56zg08ei7ss/+iMB8GA1UdIwQYMBaAFB9ZklC1Ork2zl56
      zg08ei7ss/+iMAwGA1UdEwQFMAMBAf8wDQYJKoZIhvcNAQEFBQADggEBAAVoTSQ5
      pAirw8OR9FZ1bRSuTDhY9uxzl/OL7lUmsv2cMNeCB3BRZqm3mFt+cwN8GsH6f3uv
      NONIhgFpTGN5LEcXQz89zJEzB+qaHqmbFpHQl/sx2B8ezNgT/882H2IH00dXESEf
      y/+1gHg2pxjGnhRBN6el/gSaDiySIMKbilDrffuvxiCfbpPN0NRRiPJhd2ay9KuL
      /RxQRl1gl9cHaWiouWWba1bSBb2ZPhv2rPMUsFo98ntkGCObDX6Y1SpkqmoTbrsb
      GFsTG2DLxnvr4GdN1BSr0Uu/KV3adj47WkXVPeMYQti/bQmxQB8tRFhrw80qakTL
      UzreO96WzlBBMtY=
      -----END CERTIFICATE-----'
      SAML_URL: 'http://localhost:8000/sso'
      SP_ENTITY_ID: 'http://localhost:3000/users/auth/saml/metadata'
```

## IDP Setup

First, set up your `vars` file so that it has at least one *actual username*,
the SP URL, and of course the URL it will listen on. e.g.,

```
export IDP_USERS=bobo,jdoe
export IDP_BASE_URL=http://localhost:8000
export IDP_SERVICE_URL=http://localhost:3000/users/auth/saml/metadata
```

This would make your IDP service listen on port 8000, and provide fake
credentials for "bobo" and "jdoe". The passwords will be the same as the
usernames.

Build and run the service: `make && source vars && ./bin/ipd`

## Login Process

From Rails, you'll log in as one of the provisioned users and you're good to
go! Sort of. I suspect this repo isn't quite set up properly or something, but
maybe Rails is being weird, I'm not sure. You actually have to log in *twice*.

So:

1. Visit the Rails site
2. Follow its login link
3. Fill out the form and submit
4. You'll be presented with some raw JSON for some reason: ignore this and
   close the tab
5. Open the Rails site again, and follow its login link again
6. You should now be redirected properly, and Rails should show you as being
   logged in

[1]: <https://github.com/uoregon-libraries/digital-exhibits-spotlight>
