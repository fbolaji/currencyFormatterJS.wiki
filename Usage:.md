<!doctype HTML>
<html>
	<head>
		<title>
			test currency formatter
		</title>
<style>
	p{color:blue; font-size:22px;}
</style>
	</head>
	<body>
		<div style="background:#ccc;width:50%;600px;">
			<ul>
				<li class="price">2000000.99</li>
				<li class="amount">3333.45</li>
				<li class="price">44.45</li>
				<li class="price"><span>4.45</span></li>
			</ul>
			<form><label for="deposit">Deposit</label><input id="deposit" name="price" value="4.45"></form>
			<p class="price">55.54</p>
			<p class="amount">54.54</p>
		</div>
		<script src="api/jquery.js"></script>
		<script src="locale-currency-formatter.1.1.2.js"></script>
		<script>
		 $(function(){

 		 //this constructor can take the below options

			 var testCurr = new currencyFormatter({
							  el:".price, .amount", 
							  currencySymbolPos: 'left',  
							  locale:"hu-hu",
							  extraFn: function(){
							  	console.log(this.locale);
								  $('.price, .price > span').css({"font-weight":"bold","font-size":"22px;", "color":"#ff0000"});
								  
								  $('input[name="price"]').val($('.price:last').text());
								   $('.amount').css({"font-weight":"bold","font-size":"22px;", "color":"green"});
								      
								}
							});								
			 testCurr;
			 
			 /*
			 var testCurr2 = new currencyFormatter({
							  el:".amount", 
							  currencySymbolPos: 'left',
							  locale:"en-gb",
							  extraFn: function(){
							  	console.log(this.locale);
								  $('.amount').css({"font-weight":"bold","font-size":"22px;", "color":"green"});
								}
							});								
			 testCurr2;*/

		 });

		</script>
	</body>
</html>