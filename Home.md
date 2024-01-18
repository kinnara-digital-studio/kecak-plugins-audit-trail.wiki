Welcome to the kecak-plugins-audit-trail wiki!

## Plugins

* Form Data Audit Trail Plugin
* Form Data Audit Trail Multirow Form Binder

# Form Data Audit Trail Plugin

## Configuration

1. Go to  Properties & Export (1) --> Set Plugin Default Properties (2) --> Search for Form Data Audit Trail Plugin

![image](https://github.com/kinnara-digital-studio/kecak-plugins-audit-trail/assets/5206195/d7510601-c05e-4732-be9b-2aef4c07ca10)

![image](https://github.com/kinnara-digital-studio/kecak-plugins-audit-trail/assets/5206195/b2ec4ac4-ef3d-419d-a20a-882f0373787f)

2. Choose which forms you need to record

![image](https://github.com/kinnara-digital-studio/kecak-plugins-audit-trail/assets/5206195/a50e1122-1b6f-4cf2-a27b-bddbc699f243)

Now, every time data row is being saved, the values will be captured in table `app_form_data_audit_trail`

## Plugin Properties

* _Form_ - List of forms that will be recorded

# Form Data Audit Trail Multirow Form Binder

Load data from table `app_form_data_audit_trail` as FormRowSet that ready to be consumed by form elements. Data will be filtered by __Application ID__, __Version__, __Form Table__, and __Primary Key__

## Plugin Properties
N/A