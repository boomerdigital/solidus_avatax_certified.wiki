Steps below are required for proper setup.

### 1. In the admin, configure Avatax Settings & test connection.

![image](https://cloud.githubusercontent.com/assets/6445334/17603072/8030ec10-5fdd-11e6-968b-281f6b6ca999.png)

* **Enable Avatax Logging**: Allows logging to document the tax calculation flow
* **Enable Avatax Log to STDOUT**: Different form of logging, helpful for heroku users.
* **Enable Avatax Address Validation**: Toggle address validation on ship address.
* **Refuse Checkout if Address Validation Fails**: If address validation fails, will prevent user from continuing checkout.
* **Customer can validate address in checkout**: Toggle the visibility of the Validate Ship Address button on the Checkout Address page.
* **Avatax Address Validation Countries**: Countries where address validation will be enabled, unless enable avatax address validation is false.
* **Enable Avatax Tax Calculation**: Toggle hitting the api to receive tax calculations.
* **Enable Avatax Document Committing**: Toggle creating a permanent and finalized document on Avalara.


### 2. Tax Categories
Avalara will provide you with a list of tax codes where you can create a tax category for each one your store uses.

**Note:** Shipping Tax Category and Tax Rate always need to be present and assigned to shipping methods

![image](https://cloud.githubusercontent.com/assets/6445334/17342838/0c695710-58c9-11e6-914c-d09ce2a36a11.png)


### 3. Assign Shipping Method Shipping Tax Category
![image](https://cloud.githubusercontent.com/assets/6445334/17342910/4a33ff82-58c9-11e6-93be-7d4298b6c92a.png)


### 4. Assign Products their Tax Categories
![image](https://cloud.githubusercontent.com/assets/6445334/17342979/8ac602de-58c9-11e6-9007-0a60702cffd6.png)


### 5. Create Tax Rate for EACH tax category
![image](https://cloud.githubusercontent.com/assets/6445334/17342804/d4b9bbde-58c8-11e6-80ca-2dad6b21ff9f.png)


* Rate should be set to 0.0
* Calculator should be Avalara Transaction Calculator
* Enable Included in Price for VAT/GST

![image](https://cloud.githubusercontent.com/assets/6445334/17343023/bf47535a-58c9-11e6-853e-a8195f9e6ab4.png)


If any of your client's require an avalara entity use code, please seed the use codes provided. The list is under Avalara Entity Use Code Settings.

![image](https://cloud.githubusercontent.com/assets/6445334/17343280/d0caf32e-58ca-11e6-82bb-351e79faae0f.png)

And you can assign the user their entity use code or input their exemption number.

![image](https://cloud.githubusercontent.com/assets/6445334/17343303/f07f8446-58ca-11e6-885d-ebe8adf3cea3.png)
