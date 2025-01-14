[[_TOC_]]

# Quick Reference

This is the quickref for the wiki, you may also be interested in:
| Workload |
|----------|
| [Projects Roadmap](projects-roadmap) |

| Helpful Pages |
|---------------|
| [Open Source Projects](open-source-projects) |
| [SEO Factors](seo-factors) |
| [Interesting Websites](interesting-websites) |
| [Email Signatures](email-signature) |
| [Digital Ocean Codes](digital-ocean) |
| [Demo Websites](demo-websites) |
| [Wastes Our Time...](waste-of-time) |
| [Tag Manager conversion status](tag-manager) |
| [Brookfield Sitecore info](brookfield-sitecore) |
| [Landsea info](Landsea) |
| [Important Server Things](important-server-things) |

| Guides |
|--------|
| [How-To Host](how-to-host) |
| [Developer's Guide](dev-guide) |
| [Internal IPs](internal-ips) |
| [Chromebit Guide](chromebit-guide) |
| [Pagespeed Notes](pagespeed-notes) |
| [Website Transfer Guide](website-transfer-guide) |
| [NPM Modules](npm-modules) |
| [Auth Rotate](auth-rotate) |
| [Logmein](updating-video-for-tracy-hills) |

| Checklists |
|------------|
| [Launch Checklist](launch-checklist) |
| [Start Checklist](start-checklist) |
| [New Boulevard Neighborhood](Boulevard-Neighborhood-Launch-List) |

## apps
| Name | Server | URL | Documentation | Uptime |
|------|--------|-----|---------------|--------|
| Jetstash | king | <https://app.jetstash.com/> | [Wiki](http://git.gunnjerkens.com/jetstash/jetstash/wikis/home) | Uptime Robot |
| GJ Forms | capote | <https://gjforms.com/> | Legacy Lead CRM [More Info](https://www.formtools.org/) | Uptime Robot |

## servers
| Name | Host | Location | IP | Usage | Type | Uptime | Updated / What |
|------|------|----------|----|-------|------|--------|----------------|
| [calvino(.gitlab)](servers-calvino) | digital ocean | nyc2 | 162.243.2.131 | services | vps | [View](https://uptimerobot.com/dashboard.php#776005421) | 1/25/24 apt-get, gitlab ce 16.8.1 |
| [capote(.gjforms.com)](servers-capote) | digital ocean | nyc1 | 174.138.124.53 | production | vps / NGINX / APACHE | [View](https://uptimerobot.com/dashboard.php#776757499) | 11/4/19 apt-get, ubuntu 14.04, PHP 5.5.9 (updating to 7.2 will break [floorplans](https://floorplans.gunnjerkens.com)), mysql 5.6, phpMyAdmin 4.8.5 |
| [hemingway](servers-hemingway) | digital ocean | sfo2 | 165.227.240.248 | staging | vps / APACHE | [View](https://uptimerobot.com/dashboard.php#776005420) | 7/22 apt-get, ubuntu 20.04, PHP 7.4.3, mysql 8.0, phpMyAdmin 5.1.1, wp-cli, composer, memcached |
| [hugo](servers-hugo) | digital ocean | sfo1 | 138.68.200.241 | production | vps / APACHE | [View](https://uptimerobot.com/dashboard.php#776005420) | 7/22 apt-get, ubuntu 20.04, PHP 7.4.3, mysql 8.0, phpMyAdmin 5.1.1, wp-cli, composer, memcached |
| [king](servers-king) | digital ocean | nyc1 | 138.197.227.40 | production | vps / NGINX / APACHE | [View](https://uptimerobot.com/dashboard.php#779761258) | 11/4/19 apt-get, ubuntu 14.04, PHP 5.5.9 (updating to 7.2 may break [jetstash](https://app.jetstash.com)), mysql 5.6, phpMyAdmin 4.8.5 |
| [leonard](servers-leonard) | digital ocean | sfo1 | 45.55.108.107 | production | vps / NGINX / APACHE | [View](https://uptimerobot.com/dashboard.php#793470498) | 1/13/23 apt-get, ubuntu 20.04, PHP 7.4.3, mysql 8.0, phpMyAdmin 5.2.0 |
| [martin](servers-leonard) | digital ocean | sfo1 | 45.55.108.128 | production | vps / NGINX / APACHE | [View](https://uptimerobot.com/dashboard.php#794223864) | 7/17/23 apt-get, ubuntu 20.04, PHP 8.1.2, mysql 8.0, phpMyAdmin 5.2.1 |
| [murakami](servers-murakami) | digital ocean | sfo1 | 138.68.200.28 | production | vps / APACHE | [View](https://uptimerobot.com/dashboard.php#776022708) | 7/22 apt-get, ubuntu 20.04, PHP 7.4.3, mysql 8.0, phpMyAdmin 5.1.1, wp-cli, composer, memcached |
| [php7](servers-php7) | digital ocean | sfo1 | 45.55.112.60 | production | vps / APACHE | [View](https://uptimerobot.com/dashboard.php#776757501) | 7/17/23 apt-get, ubuntu 20.04, PHP 7.4.3, mysql 8.0, phpMyAdmin 5.1.1, wp-cli, composer, memcached |
| [wilde](servers-wilde) | digital ocean | sfo1 | 45.55.111.174 | production | vps / APACHE | [View](https://uptimerobot.com/dashboard.php#777390793) | 12/7/20 apt-get, ubuntu 18.04, PHP 7.2, mysql 5.7, phpMyAdmin 4.8.5 |

## services
| Name | Server | Access | Documentation | Uptime | SSL |
|------|--------|--------|---------------|--------|-----|
| Status | Uptime Robot | <https://status.gunnjerkens.com/> | Customizable status page controlled by Uptime Robot |  |  |
| cPanel | epxhost | <http://host.epxhost.com/whm/> |  |  |  |
| Demo | hemingway | <http://demo.gunnjerkens.com/> | [Docs](http://git.gunnjerkens.com/demo/gj-demo) | Uptime Robot |  |
| Floorplans | capote | <https://floorplans.gunnjerkens.com/> | [Docs](http://git.gunnjerkens.com/internal/floor-plans-service-zend/tree/master/docs) | Uptime Robot | LE |
| GitLab | calvino | <https://git.gunnjerkens.com/> | [Docs](http://doc.gitlab.com/ce/) | Uptime Robot | LE |
| Hack | hemingway | <http://hack.gunnjerkens.com/> |  | Uptime Robot |  |
| Metadata | capote | <http://metadata.gunnjerkens.com/> | Metadata parser script. Work in progress... | Uptime Robot |  |
| Plumage | capote | <https://plumage.gjtouchscreen.com/> | [Docs](https://github.com/GunnJerkens/plumage) | Uptime Robot | LE |
| Sitemaps | murakami | <https://sitemaps.gjtouchscreen.com/> |  | Uptime Robot | CF |

## static
| Name | Server | URL | Staging | Cookie | Privacy | Hubspot | Uptime | SSL |
|------|--------|-----|---------|--------|---------|---------|--------|-----|
| Brookfield NorCal Referral | hugo | <https://brookfieldnorcalreferral.com/> | gitlab repo: brookfield-norcal-referral |  |  |  | Uptime Robot | LE |
| Origin RSVP | hugo | <https://rsvp.originmanteca.com/> |  |  |  |  | Uptime Robot | LE |
| Terramor RSVP | hugo | <https://rsvp.terramor.com/> |  |  |  |  | Uptime Robot | LE |
| TruFlexLiving | hugo | <https://truflexliving.com/> | <http://truflexliving.gjstage.com> |  |  |  | Uptime Robot | LE |
| Wagon Wheel | hugo | <https://liveatww.com/> |  |  |  |  | Uptime Robot | LE |

## touchscreens
| Name | Server | URL | SSH | DB | Uptime | SSL |
|------|--------|-----|-----|----|--------|-----|
| Bethany Crossing | murakami | <https://bethany-creek-falls.gjtouchscreen.com/> | gjadmin@murakami | WP | Uptime Robot | CF |
| Broadway Melrose | murakami | <https://broadway-melrose.gjtouchscreen.com/> | gjadmin@murakami |  | Uptime Robot | CF |
| Chandler | murakami | <https://chandler.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| Easton | murakami | <https://easton.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| Easton and Southport | murakami | <https://easton-southport.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| Heritage Grove | murakami | <https://heritagegrove.gjtouchscreen.com> | gjadmin@murakami | WP | Uptime Robot | CF |
| Horizon Lakeside | murakami | <https://horizon-lakeside.gjtouchscreen.com/> | gjadmin@murakami |  | Uptime Robot | CF |
| Origin | murakami | <https://origin.gjtouchscreen.com> | gjadmin@murakami | Plumage | Uptime Robot | CF |
| Park Place | murakami | <https://parkplace.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| Rosewood | murakami | <https://rosewood.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| Southport | murakami | <https://southport.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| Sunset Ridge | murakami | <https://sunset-ridge.gjtouchscreen.com> | gjadmin@murakami | Plumage | Uptime Robot | CF |
| The Landing | murakami | <https://landing.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| The Landing Homefinder | murakami | <https://landing-homefinder.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| The Preserve | murakami | <https://preserve.gjtouchscreen.com> | gjadmin@murakami |  | Uptime Robot | CF |
| The Strand | murakami | <https://strand.gjtouchscreen.com> | gjadmin@murakami | Plumage | Uptime Robot | CF |

## WordPress
| Name | Server | URL | Version | WP 5 Editor | Staging | PWD Rotate | Privacy | Hubspot | Uptime | SSL |
|------|--------|-----|---------|-------------|---------|--------|---------|---------|--------|-----|
| Active West Builders | wilde | <https://www.activewestbuilders.com> | 6.3.1 | Classic | <http://active.gjstage.com> | 1/11/23 |  |  | Uptime Robot | LE |
| Altair | martin (don't manage domain) | <https://altairtemecula.com> | 6.4.3 | Classic | <http://altair.gjstage.com> | 1/11/23 |  |  | Uptime Robot | LE |
| Anacapa Canyon | martin | <https://anacapanewhomes.com> | 6.5.4 | Classic | <http://anacapa.gjstage.com>. | 1/11/23 |  |  | Uptime Robot | LE |
| Bedford | leonard | <https://livebedford.com> | 6.5.4 | Classic | <http://bedford.gjstage.com> | |  |  | Uptime Robot | LE |
| Bolthouse Properties | wilde | <https://bolthouseproperties.com> | 6.5.4 | Classic | <http://bolthouse.gjstage.com> | |  |  | Uptime Robot | LE |
| Boulevard Dublin | leonard | <https://boulevarddublin.com> | 6.5.4 | Classic | <http://staging.boulevarddublin.com> |  |  |  | Uptime Robot | LE |
| Capstone Homes | martin | <https://capstonehomesaz.com> | 6.6.1 | Classic | <https://capstone.gjstage.com> |  |  |  | Uptime Robot | LE |
| Dahn Capital Investment | martin | <https://dahnci.com> | 6.4.3 | Classic | <http://dahn.gjstage.com> | 1/19/24 |  |  | Uptime Robot | LE |
| Danielian | wilde | <https://danielian.com> | 6.5.5 | Classic | <http://danielian-refresh.gjstage.com> | 1/11/23 |  |  | Uptime Robot | LE |
| Deerlake Ranch Living | leonard | <https://deerlakeranchliving.com> | 6.3.2 | Classic | <http://deerlakeranchliving.gjstage.com> |  |  |  | Uptime Robot | LE |
| ECCO Homes | tbd | tbd | 6.6.1 | Classic | <https://ecco.gjstage.com> |  |  |  | Uptime Robot | LE |
| Ellis | hugo | <https://ellistracy.com> | 6.3.2 | Classic | <http://ellis-wp.gjstage.com> |  |  |  | Uptime Robot | LE |
| Foremost | leonard | <https://foremostcompanies.com> | 6.4.1 | Classic | <http://foremost.gjstage.com> |  |  |  | Uptime Robot | LE |
| Francis Ranch | martin | <https://francisranchdublin.com> | 6.6.1 | Classic | <http://francisranch.gjstage.com> |  |  |  | Uptime Robot | LE |
| Gunn Jerkens | leonard | <https://gunnjerkens.com> | 6.3.2 | Gutenberg | <http://staging.gunnjerkens.com> |  |  |  | Uptime Robot | LE |
| Harvest | wilde | <https://harvestatlimoneira.com/> | 6.4.2 | Classic | <http://harvest.gjstage.com> |  |  |  | Uptime Robot | LE |
| Heritage Grove | leonard | <https://heritagegrovefillmore.com/> | 6.4.1 | Classic | <http://heritage.gjstage.com> | uncomment max_input_vars in php.ini - /etc/php/7.4/apache2 |  |  | Uptime Robot | LE |
| Integral Communities | wilde | <https://integralcommunities.com/> *DNS Pending | 6.1.1 | Classic | <http://integral.gjstage.com> |  |  |  | Uptime Robot | LE |
| LBSO | wilde | <https://longbeachsymphony.org> | 6.3.2 | Classic | <http://staging.longbeachsymphony.org> |  |  |  | Uptime Robot | LE |
| Liberty | martin | <https://libertyatlincoln.com> | 6.4.3 | Classic | <http://liberty.gjstage.com> |  |  |  | Uptime Robot | LE |
| Live University District | leonard | <https://liveuniversitydistrict.com> | 6.3.2 | Classic |  |  |  |  | Uptime Robot | LE |
| Marina Station | martin | <https://livemarinastation.com/> | 6.6.2 | Classic | <http://marinastation.gjstage.com/> |  |  |  | Uptime Robot | LE |
| Nana Kai | martin | <https://nanakai.com> | 6.4.3 | Classic | <http://nanakai.gjstage.com/> |  |  |  | Uptime Robot | LE |
| Park Place Ontario | wilde | <https://parkplaceontario.com> | 6.6.2 | Classic | <http://parkplace.gjstage.com/> |  |  |  | Uptime Robot | LE |
| Playa Link | leonard | <https://playalink.playavista.com> | 6.3 | Classic | <http://playalink.gjstage.com> |  |  |  | Uptime Robot | LE |
| Playa Vista | wilde | <https://playavista.com> | 6.3.2 | Classic | <http://playavista.gjstage.com> |  |  |  | Uptime Robot | LE |
| Ponderosa Homes | leonard | <https://www.ponderosahomes.com> | 6.4.3 | Classic | <http://ponderosa.gjstage.com> |  |  |  | Uptime Robot | LE |
| RiverSound | martin | <https://riversoundnapa.com> | 6.4.1 | Classic | <http://riversound.gjstage.com> |  |  |  | Uptime Robot | LE |
| San Juan Oaks | leonard | <https://sanjuanoaks.com> | 6.3.1 | Classic | <http://sanjuanoaks.gjstage.com> |  |  |  | Uptime Robot | LE |
| Shady Trails | wilde | <https://shadytrails.com/> | 6.2.2 | Classic | <https://shadytrails.gjstage.com> |  |  |  | Uptime Robot | LE |
| Sommers Bend | wilde | <https://sommersbend.com> | 6.3.2 | Classic | <http://sommers-bend.gjstage.com> |  |  |  | Uptime Robot | LE |
| Stratham Group | wilde | <https://strathamgroup.com> | 6.1.1 | Classic |  |  |  |  | Uptime Robot | LE |
| Terramor | martin | <https://terramor.com> | 6.4.3 | Classic | <http://staging.terramor.com> |  |  |  | Uptime Robot | LE |
| The Altan | wilde | <https://thealtan.com/> | 6.3.2 | Classic | <http://altan.gjstage.com> |  |  |  | Uptime Robot | LE |
| The Arboretum | wilde | <https://thearboretumliving.com/> | 6.3.1 | Classic | <http://arboretum.gjstage.com> |  |  |  | Uptime Robot | LE |
| The Black Door | leonard | <https://www.theblkdoor.com/> | 6.4.3 | Classic |  |  |  |  | Uptime Robot | CF |
| The Preserve at Chino | wilde | <https://thepreserveatchino.com/> | 6.4.3 | Classic | <http://preserve.gjstage.com> |  |  |  | Uptime Robot | LE |
| The Resort | wilde | <https://theresortliving.com/> | 6.4.3 | Classic | <http://resort.gjstage.com> |  |  |  | Uptime Robot | LE |
| The Strand | salinger | <https://thestrandmarin.com> *Redirects to Trumark | 5.9.1 | Classic |  |  |  |  | Uptime Robot | LE |
| Tracy Hills | leonard | <https://tracyhillslife.com> | 6.5.4 | Classic | <http://tracyhills.gjstage.com> | 1/11/23 |  |  | Uptime Robot | LE |
| Tracy Hills Homeowner Events | leonard | <https://events.tracyhillslife.com> | 6.1.1 | Classic | <http://tracy-hills-homeowners.gjstage.com> |  |  |  | Uptime Robot | LE |
| TruLove | hemingway | Not live yet | 5.4.1 | Classic | <http://trulove.gjstage.com> |  |  |  |  |  |

## wordpress (client hosted)
| Name | Server | URL | SSH \[port\] | Version | Staging | Cookie | Privacy | Hubspot | Notes | Uptime |
|------|--------|-----|--------------|---------|---------|--------|---------|---------|-------|--------|
| Greenscreen | client (Siteground) | <https://greenscreen.com> | u767-ditetnz14g7y@gcam1001.siteground.biz -p 18765 | 5.9.1 |  |  |  |  |  | Uptime Robot |
| Landsea WP (Custom GJ MAPS!!) | client (AWS) | <https://landseahomes.com> |  | 6.4.3 | <https://staging.landseahomes.com> |  |  |  | [Landsea info](Landsea) | Uptime Robot |
| Landsea Homes Online Offers | client (AWS) | <https://online-offer.landseahomes.com> | [root@ec2-3-213-66-185.compute-1.amazonaws.com](mailto:root@ec2-3-213-66-185.compute-1.amazonaws.com) | 6.1.1 |  |  |  |  | [Landsea info](Landsea) | Uptime Robot |
| Pacific Ventures | client | <https://pacv.com> | FTP (in LastPass) | 6.1.1 | <http://pacv.gjstage.com> |  |  |  | Uses a regular WP install. Push only theme folder, plugins and uploads. They update WP and the plugins on their own. | Uptime Robot |
| We Climb | client | <https://weclimbevs.org> | ncujflyv@104.37.86.15 | 5.5.3 | <http://weclimb.gjstage.com> |  |  |  | Uses a regular WP install. Push only theme folder, plugins and uploads. | Uptime Robot |
| Winding Creek | client | <https://windingcreekroseville.com> | FTP (in LastPass) | 5.3.2 | <http://staging.windingcreekroseville.com> <http://windingcreek.gjstage.com> |  |  |  | Uses a regular WP install. Push only theme folder, plugins and uploads. They update WP and the plugins on their own. | Uptime Robot |

## static (client hosted)
| Name | Server | URL | SSH \[port\] | Staging | Cookie | Privacy | Hubspot | Notes | Uptime |
|------|--------|-----|--------------|---------|--------|---------|---------|-------|--------|
| French Valley Airport Center | client | <https://frenchvalleyairportcenter.com> | Check Lastpass | <http://french.gjstage.com/> |  |  |  |  | Uptime Robot |

## NPM Modules

Reference: <https://www.npmjs.com/settings/gjdevteam/packages>
| Name | Package | Used By |
|------|---------|---------|
| Novel Park Homefinder | @gjdevteam/novel-park-homefinder | Novel Park website |
| Novel Park Areamap | @gjdevteam/novel-park-areamap | Novel Park website and touchscreen |
| Novel Park Sitemap | @gjdevteam/novel-park-sitemap | Novel Park website and touchscreen |
| Heritage Grove Sitemap | @gjdevteam/heritage-grove-sitemap | Heritage Grove website and touchscreen |

## misc
| Name | Server | Description | Uptime |
|------|--------|-------------|--------|
| <http://blog.ellistracy.com> | wilde | Redirects to <https://ellistracy.com/blog> using apache config file |  |
| <http://blog.playavista.com> | wilde | Redirects to <https://playavista.com/blog> using apache config file | Uptime Robot |
| <https://lbso.org> | wilde | Redirects to <https://longbeachsymphony.org/> using apache config file | Uptime Robot |
