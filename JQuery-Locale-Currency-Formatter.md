//Plugin : Locale currency formatter 
//Author : Francis Bolaji
//Date Created : 13/01/2014
//Version : 1.1.2


var currencyFormatter = (function (global, $) {
    
     localeCurrencyFormatter = function (options) {
        
        var defaults = {
            el: '.price', // element selector to format currency number
            locale: 'en-us', // locale - country
            currencySymbolPos: 'left', // default position of the locale currency symbol 
            currencySymbols: {
                "us": "$","ch": "SFr.","no": "kr","euro": "&euro;","gb": "&pound","euro": "&euro;", "rus":"&#x440;&#x443;&#x431;", "pl":"&#x7a;&#x142;", "sv":"kr", "rom":"RON","CSCZ":"K\u010D","hu":"Ft"
            }, // locale currency symbol Obj
            localeGroupA: ["en-gb","no-no","ch-ch","en-ie","it-it","de-at","da-dk","de-ch","fr-ch"], // country - locale currency symbol on the left
            localeGroupB: ["es-es","de-de", "fr-fr", "ru-ru","gc-gc","el-gr","fr-be","nl-be","fi-fi","pt-pt","pl-pl","sv-se","ro-ro","cs-cz","hu-hu"], // country - locale currency symbol on the right
            extraFn: function () {} // as a callback or extra requirement
        };

        this.options = $.extend({}, defaults, options);
        this.elem = $(this.options.el);
        this.locale = this.options.locale;
        this.currSymbols = this.options.currencySymbols;
        this.currSymbolPos = this.options.currencySymbolPos;
        this.localeGroupA = this.options.localeGroupA;
        this.localeGroupB = this.options.localeGroupB;
        this.callback = this.options.extraFn;
       this.init();

    };
    

    
     localeCurrencyFormatter.prototype = {
        init: function () {
            this.clonedOriginalNumber();

            if (typeof (this.callback) === "function") {
                this.options.extraFn();
            }

        },
        clonedOriginalNumber: function () { //function to clone original stringNumber and store in a data-cloned-num attribute of its element.
            var t = this;
            this.curr = $(this.options.el);
            this.locale = this.options.locale;
            this.currSymbols = this.options.currencySymbols;
            this.localeGroupA = this.options.localeGroupA;
            this.localeGroupB = this.options.localeGroupB;
            this.dataAttr = "";

            this.curr.each(function () {
                var $this = $(this);
                var clonedNum = $this.text(); //assuming it is a currency number always.
                t.dataAttr = $this.attr('data-cloned-num', clonedNum);
                t.dataAttr = $this.attr('data-cloned-num');
                t.localeNotifier(t.dataAttr, $this, t.locale, t.currSymbols);
            });
        },
        currencySymbolOnLeft: function (x, el, pos, cntry, currSymbols) { //  currency symbol on the left
            var t = this;
            this.elem = $(el);
            this.num = parseFloat(isNaN(x) ? 0 : x).toFixed(2);
            this.cntryLocale = cntry;
            this.currPos = pos;
            this.currSymbol = currSymbols;
            //this.otherFormatStringNum;
            //this.formattedStringNum;
            var c;
            var regEX = (/\B(?=(\d{3})+(?!\d))/g);
            var spaceSep = " ",
                commaSep = ",",
                decSep = ".",
                approsSep = "'";

            this.otherFormatStringNum = this.num.toString();
            this.otherFormatStringNum = this.otherFormatStringNum.replace('.', commaSep);

            this.formattedStringNum = this.num.toString();


            switch (this.cntryLocale) {
                case "en-us":
                    this.elem.html("&nbsp;" + this.currSymbol.us + "&nbsp;" + this.formattedStringNum.replace(regEX, commaSep));
                    break;
                case "en-gb":
                    this.elem.html("&nbsp;" + this.currSymbol.gb + "&nbsp;" + this.formattedStringNum.replace(regEX, commaSep));
                    break;
                case "en-ie":
                    this.elem.html("&nbsp;" + this.currSymbol.euro + "&nbsp;" + this.formattedStringNum.replace(regEX, commaSep));
                    break;
                case "no-no":
                    this.formattedStringNum = this.otherFormatStringNum;
                    this.elem.html("&nbsp;" + this.currSymbol.no + "&nbsp;" + this.formattedStringNum.replace(regEX, spaceSep));
                    break;
                case "ch-ch":
                    this.elem.html("&nbsp;" + this.currSymbol.ch + "&nbsp;" + this.formattedStringNum.replace(regEX, approsSep));
                    break;
                default:
                    this.formattedStringNum = this.otherFormatStringNum;
                    this.elem.html("&nbsp;" + this.currSymbol.euro + "&nbsp;" + this.formattedStringNum.replace(regEX, decSep));
            }

        },
        currencySymbolOnRight: function (x, el, pos, cntry, currSymbols) {
            this.elem = $(el);
            this.cntryLocale = cntry;
            this.num = parseFloat(isNaN(x) ? 0 : x).toFixed(2);
            this.pos = pos;
            this.currSymbol = currSymbols;
            this.stringNum = this.num.toString();
            this.sumtotalNum = this.stringNum.replace('.', ',');
            this.formattedStringNum = this.stringNum.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
            this.formattedStringNumII = this.stringNum.replace(/\B(?=(\d{3})+(?!\d))/g, " ");
            var c;


            switch (this.cntryLocale) {
                case "fr-fr":
                    this.elem.html("&nbsp;" + this.formattedStringNumII + "&nbsp;" + this.currSymbol.euro);
                    break;
                case "ru-ru":
                    $(el).html("&nbsp;" + this.formattedStringNumII + "&nbsp;" + this.currSymbol.rus);
                    break;
                default:
                    this.formattedStringNum = this.sumtotalNum;
                    this.elem.html("&nbsp;" + this.formattedStringNum.replace(/\B(?=(\d{3})+(?!\d))/g, ".") + "&nbsp;" + this.currSymbol.euro);


            }



        },
        localeNotifier: function (n, el, locale, currSymbols) {
            var t = this;
            t.x = parseFloat(n).toFixed(2);
            t.el = el;
            t.currSymbols = currSymbols;
            t.ctrylocale = locale;

            t.localeLeftArr = this.options.localeGroupA; //left aligned currency symbol
            t.localeRightArr = this.options.localeGroupB; //right aligned currency symbol

            var posLeft = "left",
                posRight = "right";

            var findInGroup1 = $.inArray(t.ctrylocale, t.localeLeftArr);
            var findIngroup2 = $.inArray(t.ctrylocale, t.localeRightArr);

            if (t.localeLeftArr[findInGroup1] == t.ctrylocale) {
                console.log("in locale group 1");
                this.currencySymbolOnLeft(t.x, t.el, posLeft, t.ctrylocale, t.currSymbols);

            } else if (t.localeRightArr[findIngroup2] == t.ctrylocale) {
                console.log("in locale group 2");
                this.currencySymbolOnRight(t.x, t.el, posRight, t.ctrylocale, t.currSymbols);

            } else {
                console.log("can't find this " + t.ctrylocale);
                return;

            }

        }
    };
    
    
    return localeCurrencyFormatter;
    
    
}(window, jQuery));