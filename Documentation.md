# Installation

To use Image-Charts function on Excel web (Office 365), please follow these instructions:
- Download our [manifest.xml](https://gitlab.com/image-charts/connectors-excel-office-365/-/raw/main/manifest.xml?inline=false), it will be used to tell Excel "these are our functions"
- Open your Excel file on the web
- In Excel, go to Insert > Office Add-ins > Upload My Add-in
- Select the manifest.xml you downloaded
- Click on "Upload" button

You should now be able to use the `IMAGECHARTS.SIGN_URL(link; account_id; secret_key)` function

# Usage

### `IMAGECHARTS.SIGN_URL(link; account_id; secret_key)`

Use this function to sign an url for an enterprise account. Please [see the enterprise documentation](https://documentation.image-charts.com/enterprise/) for the benefits of having an enterprise account.
Parameters:
- `link`: the image-charts link you want to use, with all the parameters except `icac` & `ichm`. Please [see the documentation](https://documentation.image-charts.com/) for the available parameters.
- `account_id`: your image-charts enterprise account_id, please subscribe to a plan on [Image Charts website](https://www.image-charts.com/) us if you want to use an enterprise account.
- `secret_key`: this is the key provided with your account.