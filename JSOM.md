<script src="/faq/SitePages/_layouts/15/sp.runtime.js" type="text/javascript"></script>
<script src="/faq/SitePages/_layouts/15/sp.js" type="text/javascript"></script>
<script src="https://code.jquery.com/jquery-2.2.4.min.js" type="text/javascript"></script>
<script type="text/javascript">
$(function () {
GetFAQList();
});
function GetFAQList() {
var clientContext = new SP.ClientContext.get_current();
var oList = clientContext.get_web().get_lists().getByTitle('TestList');
this.collListItem = oList.getItems("");
clientContext.load(collListItem);
clientContext.executeQueryAsync(
Function.createDelegate(this, this.onQuerySucceeded),
Function.createDelegate(this, this.onQueryFailed)
);
}
function onQuerySucceeded(sender, args) {
var listItemEnum = collListItem.getEnumerator();
var ProductInfo = '<thead' +
'<tr>' +
'<th>ID</th>' +
'<th>Name</th>' +
'<th>Desc</th>' +
'</tr>' +
'</thead>';
ProductInfo += '<tbody>';
while (listItemEnum.moveNext()) {
var oListItem = listItemEnum.get_current();
ProductInfo += '<tr>' +
'<td><img alt="Q" src="http://srv-sps-dev/faq/SiteAssets/img/q.jpg" /></td>' +
'<td style="font-weight: bold">' + oListItem.get_item('Title') + '</td>' +
'<td></td>' +
'</tr>' +
'<tr>' +
'<td></td>' +
'<td>' + oListItem.get_item('Desc') + '</td>' +
'<td><img alt="A" src="http://srv-sps-dev/faq/SiteAssets/img/a.jpg" /></td>' +
'</tr>';
}
ProductInfo += '<tbody>';
$('#products').html(ProductInfo);
}
function onQueryFailed(sender, args) {
alert('Request failed. ' + args.get_message() + '\n' + args.get_stackTrace());
}
</script>
<br /> <a href="#">Add new</a> <hr />
<input id="Button1" type="button" value="Get FAQ" onclick=" GetFAQList()" />
<table id="products" style="width: 100%;"></table>
