
<nav>
  <ul>
    <li><a href="#section1">1. The Plugin</a></li>
    <li><a href="#section2">2. Our Support</a></li>
    <li><a href="#section3">3. Plugin Installation</a> <ul>
        <li><a href="#subsection1">3.1 Install and Activate via Shopware Admin</a></li>
        <li><a href="#subsection2">3.2 Plugin Activation</a></li>
        <li><a href="#subsection3">3.3 Logfile</a></li>
       </li>
    <li><a href="#section4">4. Plugin Configuration</a> <ul>
        <li><a href="#subsection4">4.1 Article Taxcode</a></li>
        <li><a href="#subsection5">4.2 Shipping Taxcode and Other Options</a></li>
        <li><a href="#subsection6">4.3 Net Price Configuration</a></li>
        <li><a href="#subsection7">4.4 Vouchers</a></li>
       </li>
   <li><a href="#section5">5. After Sale Features</a> <ul>
        <li><a href="#subsection8">5.1 Order Committing</a></li>
        <li><a href="#subsection9">5.2 Order Cancellation</a></li>
        <li><a href="#subsection10">5.3 Refunds</a></li>
  </ul>
</nav>



<p>Shopware versions: From 6.4.8.0&nbsp;&ndash; 6.4.10.0<br />
Module Language : english<br />
PHP version : 7 or greater<br />
More information on Avalara:&nbsp;<a href="http://www.avalara.com/">http://www.avalara.com/</a></p>

<p>&nbsp;</p>

<p><strong>This manual shows you step by step how to install the plugin to your online shop. Please test the installation and the configuration of the plugin on a test system before installing it on your live shop.</strong></p>



<h2 id="section1">1. The Plugin</h2>

<p>The Avalara Shopware Plugin enables an easy handling of exporting products to countries like Canada and the USA. The USA is known for an unclear tax system. So Avalara is taking over the accounting of taxes. The Plugin connects your Shopware Shop with Avalara. For each transaction to selected countries, the customers of your shop will get a runtime tax-result for their current order. After an Ordering the data and the tax-result will be transmitted to Avalara and Avalara will report the taxes to the corresponding government.<br />
The module offers a multitude of settings to adapt your products to each tax-system.</p>

<h2 id="section2">2. Our Support</h2>

<p>If you have questions concerning your AvaTax Account, pricing,&nbsp;tax calculation, or need help by setting up your Avalara Account please contact&nbsp;Avalara:&nbsp;<a href="https://www.avalara.com/us/en/index.html">https://www.avalara.com/us/en/index.html</a><br />
If you need help while using our plugin, please contact support@mediaopt.de. Please understand that you&nbsp;will be charged for our support according to our support contract rules, where support includes plugin onboarding and&nbsp;custom updates.&nbsp;</p>


<h2 id="section3">3. Plugin Installation</h2>

<p>Before you begin with the installation process, backup your database and your online shop. If you have concerns about installing the Plugin, let this job be done by a professional, or feel free to contact us for help. Please, follow this instruction carefully for an undisturbed use.</p>

<h3 id="subsection1">3.1 Install and Activate via Shopware Admin</h3> 

<ul>
	<li>Log in to your shop backend.</li>
	<li>Go to:&nbsp;<em>Extensions&nbsp;&gt; My extensions.</em></li>
	<li>Click the button&nbsp;<em>Upload extension</em>.</li>
	<li>Choose a zip-archive with the plug-in and upload it.</li>
	<li>Click&nbsp;<em>Install.</em></li>
</ul>

<h3 id="subsection2">3.2 Plugin Activation</h3> 

<p>Click switch-on&nbsp;button on the left. Configure the Plugin in&nbsp;<em>Extensions&nbsp;&gt; My extensions</em>&nbsp;by clicking on &quot;...&quot; and&nbsp;<em>Configuration</em>.</p>

<p><img alt="" src="https://projects.mediaopt.de/system/rich/rich_files/rich_files/000/001/491/original/Screenshot%202022-04-08%20174113.png" /></p>

<p>Fill in your credentials, edit your configuration, enter your&nbsp;origin address and save the Plugin settings.</p>

<p><img alt="" data-rich-file-id="1508" src="/system/rich/rich_files/rich_files/000/001/508/original/Screenshot%202022-05-06%20092552.png" /></p>

<p><strong>Credentials:</strong></p>

<ul>
	<li><strong>Live mode:</strong>&nbsp;Choose between working in live or test operation</li>
	<li><strong>Account number:</strong>&nbsp;Fill in an account name for your Avalara account</li>
	<li><strong>License key:</strong>&nbsp;Fill in a passwort for your Avalara account</li>
	<li><strong>Company code:</strong>&nbsp;Fill in a company code you used in the Avalara admin console</li>
	<li><strong>Tax caluclation mode:&nbsp;</strong>USA / USA &amp; Canada / No validation</li>
	<li><strong>Send get tax only:&nbsp;</strong>Only taxes are fetched, but no other calls (commits, etc.) are being made</li>
	<li><strong>Address Validation</strong>: Yes / No</li>
	<li><strong>Test connection:&nbsp;</strong>Validate your credentials&nbsp;</li>
</ul>

<p><img alt="" src="https://projects.mediaopt.de/system/rich/rich_files/rich_files/000/001/488/original/Screenshot%202022-04-08%20175839.png" /></p>

<p><strong>Order status:</strong></p>

<ul>
	<li><strong>Cancel Status:&nbsp;</strong>which Shopware status would trigger cancelling on AvaTax.</li>
	<li><strong>Refund Status:&nbsp;</strong>which Shopware status would trigger refunding on AvaTax.</li>
</ul>

<p>Note that if you wish to have more order statuses (like refund) they must be implemented separately by your developer team, see here: <a href="https://docs.shopware.com/en/shopware-6-en/tutorials-and-faq/create-new-order-and-payment-status">https://docs.shopware.com/en/shopware-6-en/tutorials-and-faq/create-new-order-and-payment-status</a></p>

<p><img alt="" data-rich-file-id="1509" src="/system/rich/rich_files/rich_files/000/001/509/original/Screenshot%202022-05-06%20092607.png" /></p>

<p><strong>Origin address:</strong></p>

<p>Fill in your business address data of your concern. Note: if you have a warehouse plugin, then for each article you can specify own origin address that would be used by our Avalara plugin. Wenn not specified, the one in the Avalara configuration will be used.&nbsp;</p>

<p><strong>Check address</strong>: check the validity of the origin address</p>

<p><strong>Don&#39;t forget to save the configuration.</strong></p>


<h3 id="subsection3">3.3 Logfile</h3> 

<p>The log file will be created on a first logged event depending on a chosen log level:</p>

<ul>
	<li>For the log level&nbsp;<em>Error&nbsp;</em>only errors will be logged.</li>
	<li>For the log level&nbsp;<em>Info</em>&nbsp;each Avalara call will be reported to the logfile.</li>
	<li>For the log level&nbsp;<em>Debug</em>&nbsp;some additional debug information will alse be reported to the file.</li>
</ul>


<h2 id="section4">4. Plugin Configuration</h2>

<p>Avalara has to identify the tax rates for a specific product with Avalara Taxcode&nbsp;which precisely identify the correct tax for a class of products.<br />
To find the correct Taxcode, use Avalara taxcode finder:&nbsp;<a href="http://taxcode.avatax.avalara.com/">http://taxcode.avatax.avalara.com/</a>.<br />
<em>Notice: There is a default taxcode, if the sold product is not linked to a taxcode</em></p>

<h3 id="subsection4">4.1 Article Taxcode</h3> 

<p>You can upload your articles database to AvaTax with the Avalara taxcodes assigned to the Shopware Product-ID, this ID will be sent by the plug-in when requesting Avalara tax calculation.</p>

<p>Or you can type a corresponding tax code either&nbsp;in <strong>Catalogues -&gt; Products -&gt; Product -&gt; Specifications -&gt; Customer fields -&gt; Product Tax Code:</strong></p>

<p><img alt="" data-rich-file-id="1504" src="/system/rich/rich_files/rich_files/000/001/504/original/Screenshot%202022-05-02%20163256.png" /></p>

<p>or in <strong>Catalogues -&gt; Categories -&gt; Category -&gt; Custom fields -&gt; Category Tax Code</strong> for Category Tax configuration.</p>

<p><img alt="" data-rich-file-id="1505" src="/system/rich/rich_files/rich_files/000/001/505/original/Screenshot%202022-05-02%20163405.png" /></p>

<p>&nbsp;</p>

<h3 id="subsection5">4.2 Shipping Taxcode and Other Options</h3> 

<p>Dispatching goods in several ways can also change the taxe rates. So you can insert a Taxcode for shipping:&nbsp;<em>Settings - Shipping - Shipping Method - Custom fields: Shipment Tax Code.</em><br />
A default value is &quot;<em>FR010000</em>&quot;.</p>

<p><img alt="" src="https://projects.mediaopt.de/system/rich/rich_files/rich_files/000/001/486/original/Screenshot%202022-04-08%20180225.png" /></p>

<p>&nbsp;</p>

<h3 id="subsection6">4.3 Net Price Configuration</h3> 

<p>Please note that the correct way to configure net prices in your shop is via customer groups:</p>

<p><img alt="" data-rich-file-id="1682" src="/system/rich/rich_files/rich_files/000/001/682/original/thumbnail_image011.png" /></p>

<p>If you desire to have net prices in your shop channel, please select tax display - Net.</p>

<p>It is <strong>incorrect </strong>to set the option &quot;Tax free B2C&quot; to active for the US or Canada in order to achieve this objective, unless you explicitly wish to have no taxes added to the final amount. The plugin is listening to the customer group configuration, and this is a correct behavior.<br />
Please always check you customer group tax configuration if you have questions to how taxes are calculated by the plugin in your shop channel with this customer group.</p>

<h3 id="subsection7">4.4 Vouchers</h3> 

<p>Note that if you have a discount, that discount is split across all the items in the order according to their contribution to the total price. The tax is then applied to each discounted item.&nbsp;</p>

<p>Please remember: if you have net prices in your sales channel, the customer group, assigned to your voucher (e.g. Club members) must also have net tax calculation activated, or else the tax calculated on a discounted item will be included (gross).</p>


<h2 id="section5">5. After Sale Features</h2>

<p><b>Please note:&nbsp;</b>the tax will not be recalculated after adding a new address in the administration. So if you need to change an address of some client, cancel the order first, and ask the client to make it anew.&nbsp;</p>

<p>To handle committing, cancelation or changing an order, the Avalara Plugin offers following features:</p>

<h3 id="subsection8">5.1 Order committing</h3> 

<p>Happens automatically, once you submit order.&nbsp;</p>

<p>Note that unless there is a positive answer from Avalara, the order will not be commited. It does not apply to the orders where the AvaTax calculation was not triggered.</p>

<h3 id="subsection9">5.2 Order Cancellation</h3> 

<p>If you change an order status to the one specified in the Avalara Configuration for &quot;Cancel Tax&quot; operation, cancelling will be triggered.</p>

<h3 id="subsection10">5.3 Refunds</h3> 

<p>If you change an order status to the one specified in the Avalara Configuration for &quot;Refund&quot; operation, refunding will be triggered.me</p>
