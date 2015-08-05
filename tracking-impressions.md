In order to track impressions, you must install the following code:

JavaScript version:
```js
   traffic_score_data = {
        account_id: 'NNNNNNN',
        event: 'IMPRESSION',
        event_options:{
            impression_id: '',
            campaign_id: 'NNNNNNN',
            cost_model: '', //cpa, cpc, cpm
            cost: '',
            target_url: '',
            banner_id: '',
            zone_id: '',
            advertiser_id: ''
        }
    };

//GTM
(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'//www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-FVTLK5');
//GTM

```


HTML Version:
```html
<script>
   traffic_score_data = {
        account_id: 'NNNNNNN',
        event: 'IMPRESSION',
        event_options:{
            impression_id: '',
            campaign_id: 'NNNNNNN',
            cost_model: '', //cpa, cpc, cpm
            cost: '',
            target_url: '',
            banner_id: '',
            zone_id: '',
            advertiser_id: ''
        }
    };
</script>
<!-- Google Tag Manager -->
<noscript><iframe src="//www.googletagmanager.com/ns.html?id=GTM-FVTLK5"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'//www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-FVTLK5');</script>
<!-- End Google Tag Manager -->

```
