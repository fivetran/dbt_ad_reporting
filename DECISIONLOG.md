## Decision Log

### Reporting Hierarchy
In our research, we have found the typical ad reporting hierarchy to be as follows:
```
Account
└── Campaign
    ├── Ad Group
    │   ├── Ad
    ├──  URL
    ├── Search
    └── Keyword
```
Where Account > Campaign > Ad Group > Ad and Search and Keyword reports are created at the Ad Group Level. Depending on the platform, URL reports can be at the Ad Level or the Ad Group level so we have made the decision to provide only reporting at the Ad Group level to be inclusive of all our platforms.

### Linkedin Campaign Group and Campaign Mapping
Linkedin's "campaign group" reporting is the equivalent to all other platforms' "campaign" reporting; similarly, Linkedin's "campaign" reporting is equivalent to all other platforms' "ad group" reporting. Therefore, the Ad Reporting campaign model and ad group model each reflect the proper roll up for Linkedin with respects to other platforms.

### Snapchat Ad Account Report Metrics Associated with Deleted Entities
Snapchat Ads will hard-delete entities (i.e. ads, ad squads, campaigns, accounts) from their `*_history` tables but retain associated records in their respective `*_hourly_report` tables. This typically does not pose an issue for our `not_null` tests on our Ad Reporting and Snapchat Ads end models, as most entities have their own `<entity>_hourly_report` source tables that come with the appropriate entity-level ID. However, `snapchat_ads__account_report` (and the downstream `ad_reporting__account_report` model) draws from the Snapchat `ad_hourly_report` table, rolls it up to the account level, and joins in the ad `account_id` using history tables. Thus, if any ad report record is associated with a deleted ad, campaign, ad squad, or account, the ad `account_id` will be `null`.

We have opted to keep these records in `snapchat_ads__account_report` and `ad_reporting__account_report`, as it may be valuable to know that non-zero ad metrics are associated with deleted entities (though null-account Snapchat records will be grouped together). However, we have changed the severity of the `not_null` test on ad `account_id` to be `warn` instead of `error`.

If you would like to disable this `not_null` test completely to avoid warnings, add the following to your root project `dbt_project.yml`:
```yml
tests:
  snapchat_ads:
    not_null_snapchat_ads__account_report_ad_account_id:
      +enabled: false
  ad_reporting:
    not_null_ad_reporting__account_report_account_id:
      +enabled: false
```

### Timezone Considerations

The following table documents timezone differences across platforms in the `dbt_ad_reporting` package. These differences exist due to the following reasons:

- Ad platforms send pre-aggregated data that cannot be back-calculated to a finer granularity to account for timezone differences. 
- Some platforms offer hourly report data, which could potentially be standardized. However, this approach does not ensure full coverage due to non-standard timezones, such as ±30-minute and ±45-minute offsets.

Although this presents challenges within this package, customers can achieve standardization by configuring all Ad accounts and connectors to UTC whenever possible.

As of January 2025:

| Platform | Grain of Data | Timezone |
|----------|---------------|----------|
| Amazon Ads | Day | CLIENT SET in Amazon Ads |
| Apple Search Ads | Day | CLIENT SET in Fivetran Connector to either UTC or the Apple Search Ads account timezone |
| Facebook Ads | Day | CLIENT SET in Facebook Ads |
| Google Ads | Hour (account, campaign, ad group) and Day (ad) - package uses daily reports | CLIENT SET in Google Ads |
| Linkedin Ad Analytics | Day | UTC |
| Microsoft Advertising | Hour - package uses daily reports | CLIENT SET in Microsoft Ads, UTC if not set|
| Pinterest Ads | Hour - package uses daily reports | UTC |
| Reddit Ads | Day | UTC |
| Snapchat Ads | Hour | UTC |
| TikTok Ads | Hour | UTC |
| Twitter Ads | Day | CLIENT SET in Twitter Ads |

### Facebook Ads Account-Level Data in Country and Region Campaign Reports

The `ad_reporting__monthly_campaign_country_report` and `ad_reporting__monthly_campaign_region_report` models present data at the monthly, geography, and campaign levels. However, for Facebook Ads, geographic performance data is only available at the _account_ level and does not include campaign data.

We have opted to still include Facebook Ads in these models, but have denoted this difference by setting the `campaign_name` value to `Account-level` and the `campaign_id` as null for Facebook Ads.

### Monthly Grain of Country and Region Campaign Reports

Most of the models in this package reflect ad data at the daily grain for each platform and tracked entity (campaign, keyword, etc.). However, the `ad_reporting__monthly_campaign_country_report` and `ad_reporting__monthly_campaign_region_report` models, as reflected in their names, present data at the *monthy* level.

We have opted for this grain because Linkedin Ads currently only provides geographic performance data by month. Therefore, we have rolled up other platforms' country and region reports from the day to month to align with Linkedin Ads. The upstream individual platforms' models (such as `tiktok_ads__campaign_country_report` or `microsoft_ads__campaign_region_report`) remain at the daily grain and can be leveraged.

Please reach out and create an [issue](https://github.com/fivetran/dbt_ad_reporting/issues) if you would like to see daily geo-based Ad Reporting reports.

### Account Currency
Each end model has a `currency` column with the account's currency code, taken from each platform (the field is named `currency`, `currency_code`, `account_currency` or `campaign_currency` depending on the platform). Spend and other monetary values are labeled with this currency, not converted. Converting would need exchange rates and a rate-date choice, which depend on each customer's reporting needs, so totals across accounts or platforms should be grouped by `currency`, or joined to the customer's own exchange rates on `currency` and `date_day`.

We assume one currency per account and use each platform's latest account record. If an account's currency ever changed, earlier dates show the latest currency. Twitter (X) accounts have no currency field, so `dbt_twitter` derives it from the account's campaigns, and leaves it null if they disagree.

