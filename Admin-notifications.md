To create a new note you have to:
* Install and activate [WooCommercre Admin Test Helper](https://github.com/woocommerce/woocommerce-admin-test-helper).
* Go to `Tools` > `WCA Test Helper` > `Admin notes`.

![](https://user-images.githubusercontent.com/1314156/122569914-9b201000-d021-11eb-85dc-79fc6af698ff.png)

### Note types
There are 3 type of notes:
#### 1 - Info
* These notes will be visible in the Inbox Notification panel.
* There are 3 different layouts:

`Plain`

![](https://user-images.githubusercontent.com/1314156/122573094-ca844c00-d024-11eb-9dbb-2eb3fe2eca14.png)

`Thumbnail`

![](https://user-images.githubusercontent.com/1314156/122573124-d1ab5a00-d024-11eb-81cf-28940e5bdb2c.png)

`Banner`

![](https://user-images.githubusercontent.com/1314156/122573140-d6700e00-d024-11eb-91c3-dca97d2e3b1f.png)

#### 2 - Update
* This is a `high priority` store alert and will be displayed at the top of WooCommerce Admin pages.

![](https://user-images.githubusercontent.com/1314156/122575089-c0634d00-d026-11eb-9650-095e6b6f75e5.png)

#### 3 - Email
* These notes are sent by email.
* The helper plugin will create the note, but in order to send it to your email, you will need the [site option](https://github.com/woocommerce/woocommerce-admin-test-helper/wiki/Update-option): `woocommerce_merchant_email_notifications` set as `yes` and [run `wc_admin_daily` cron job](https://github.com/woocommerce/woocommerce-admin-test-helper/wiki/Tools) under the `Tools` tab. The email will be sent to every site administrator.

![](https://user-images.githubusercontent.com/1314156/122573776-539b8300-d025-11eb-95c3-ac5ce37a2ce6.png)