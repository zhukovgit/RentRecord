# RentRecord
This keeps track of payments between tenants and landlords with firebase based data sync.
NOTE TO SELF: If I name the files- RentRecord_Tenant.apk and RentRecord_Landlord.apk the json has to say
 "LandlordApkUrl": "https://github.com/zhukovgit/RentRecord/releases/download/1.2.0/RentRecord_Landlord.apk",
"TenantApkUrl": "https://github.com/zhukovgit/RentRecord/releases/download/1.2.0/RentRecord_Tenant.apk",

The link has to be the exact address where the file is hosted. remember this.


For windows, after publishing as windows machine, go to bin\Release\net9.0-windows10.0.19041.0\win10-x64\publish\, select all contents inside the folder, and zip them using 7-Zip as:
RentRecord_Landlord_Win.zip or RentRecord_Tenant_Win.zip
Update the json on here (on the left of this window called "version.json" to 
"VersionCode": 2,
  "VersionName": "1.1.0",

  from 

  "VersionCode": 1,
  "VersionName": "1.0.0",
This is an example. Change numbers in increments.
