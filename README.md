# GotPhoto API integration and MCP server: connect GotPhoto to ChatGPT, Claude and any AI agent

**GotPhoto API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your GotPhoto account.** GotPhoto has no official MCP server and no ChatGPT or Claude app; its Admin API v4 is documented, but access is for recognized Lab partners and Enterprise customers only (checked 28 Nov 2026). Cotlet.dev connects your own signed-in GotPhoto account to any AI agent, so you ask in plain words and the AI helps you renew expired download links, check cart reminders per job, fix student data before export, check names lists and archive old jobs.

## What you can ask

> Communication > Cart Reminders (https://help.gotphoto.com/en/support/use-automated-abandoned-cart-reminders-basket-reminders)

> Job > Communication (https://help.gotphoto.com/en/support/how-to-offer-free-prints-downloads-or-packages)

> Order details > Downloads (https://help.gotphoto.com/en/support/renew-expired-download-links-for-downloads)

> Job > Manual Revision (https://help.gotphoto.com/en/support/use-manual-revision-for-photo-orders)

> Student Data Export (https://help.gotphoto.com/en/support/fix-missing-students-or-photos-in-the-student-data-export)

## What school, sports and event photographers who run their jobs in GotPhoto ask their AI to do in GotPhoto

From school, sports and event photographers who run their jobs in GotPhoto' posts on Reddit, forums, review sites and the GotPhoto help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Abandoned cart reminders per job | "Communication > Cart Reminders (https://help.gotphoto.com/en/support/use-automated-abandoned-cart-reminders-basket-reminders)" | Daily |
| Repeat school: past buyers marked as buyers | "Job > Communication (https://help.gotphoto.com/en/support/how-to-offer-free-prints-downloads-or-packages)" | When you ask |
| Renew expired download links | "Order details > Downloads (https://help.gotphoto.com/en/support/renew-expired-download-links-for-downloads)" | Daily |
| Orders waiting for manual revision | "Job > Manual Revision (https://help.gotphoto.com/en/support/use-manual-revision-for-photo-orders)" | Daily |
| Missing students or photos before export | "Student Data Export (https://help.gotphoto.com/en/support/fix-missing-students-or-photos-in-the-student-data-export)" | When you ask |
| Names list upload and tag check | "Job > Names lists (https://help.gotphoto.com/en/support/photo-upload-options-in-gotphoto)" | When you ask |
| Season sales numbers to a sheet | "Jobs and Orders (https://help.gotphoto.com/en/support/the-order-details-page)" | Your own endpoint, called from a sheet or n8n |
| Archive completed jobs in bulk | "Jobs > Bulk archive (https://www.gotphoto.com/releases/october-2026/)" | Monthly |
| Manual order entry for paper orders | "Order Entry (https://help.gotphoto.com/en/support/manually-input-orders-via-order-entry)" | When you ask |
| Production list for self-fulfilled products | "Production tab (https://help.gotphoto.com/en/support/use-the-production-tab-for-self-fulfilled-products)" | Weekly |
| Download originals of a job | "Photo Management > Download originals (https://help.gotphoto.com/en/support/download-original-photos-from-a-job-or-album)" | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## GotPhoto API

GotPhoto documents an Admin API v4, and access is available exclusively to recognized Lab partners and Enterprise customers on a custom plan (checked 28 Nov 2026). With Cotlet.dev you build your own GotPhoto API: show your AI agent a job once in your signed-in GotPhoto account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/gotphoto

Endpoints you can build in a few minutes (none of them exists until you build it):

- `open-carts`: Jobs with their open carts and the cart reminder setting
- `expired-links`: Digital orders whose download link expired, with the customer contact
- `names-list-check`: Duplicates, missing emails and students without a photo in a names list
- `season-report`: Jobs with orders, revenue, conversion and fees, ready for a sheet
- `link-renewals`: Renew the download link of one order after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/open-carts`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its GotPhoto tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"gotphoto":{"command":"uvx","args":["gotphoto-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t gotphoto-mcp .
docker run -i --rm -e COTLET_API_KEY gotphoto-mcp
```

Tools: `gotphoto_guide`, `gotphoto_status`, `gotphoto_open`, `gotphoto_read`, `gotphoto_click`, `gotphoto_type`, `gotphoto_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install gotphoto-mcp        # or run it once: uvx gotphoto-mcp connect
gotphoto-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 gotphoto_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 gotphoto_agent.py status    # is GotPhoto ready in your Cotlet.dev account
python3 gotphoto_agent.py guide     # GotPhoto screens and sign-in link
python3 gotphoto_agent.py read      # open GotPhoto, read the page, close the browser
python3 gotphoto_agent.py tools     # list Cotlet.dev tools
python3 gotphoto_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in GotPhoto

These are real jobs GotPhoto users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in GotPhoto account.

### Carts and customer emails

#### Which GotPhoto jobs have the most open carts, and can AI check that cart reminders are on and show me the email text?

Yes. GotPhoto sends automated abandoned-cart reminders on its own once they are switched on under Communication, Cart Reminders. With Cotlet, your agent reads your jobs in your signed-in account, ranks them by open carts, checks which have reminders on and shows you the email text. An automation can send you the list every morning. It only reads.

Ask your agent: "Which GotPhoto jobs have the most open carts? Check that cart reminders are on for each and show me the reminder email text."

As an API endpoint: Yes. Save the open-cart list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get it in Slack or email.

#### For my repeat schools, can AI list parents tagged as buyers who should get the new-shoot emails in GotPhoto and fix the audience?

Yes. GotPhoto sets who gets a job's emails in the job's Communication area. With Cotlet, your agent reads the parents tagged as buyers from the earlier shoot and updates the audience of the new job to match. Nothing is changed until you say yes. After that it does the whole audience fix itself.

Ask your agent: "For the new Lincoln Elementary job, list parents tagged as buyers from last year who should get the new-shoot emails and show me the audience fix first."

### Orders and downloads

#### Can AI list GotPhoto digital orders whose download link expired, renew each and tell me who to email?

Yes. GotPhoto lets you renew an expired download link from the order's Downloads section. With Cotlet, your agent lists the digital orders with an expired link in your signed-in account, renews each one and gives you the customers to email. Nothing is renewed until you say yes.

Ask your agent: "List GotPhoto digital orders whose download link expired, then show me the list. After my OK, renew each link and tell me who to email."

As an API endpoint: Yes. Save the expired-link list as an endpoint in Cotlet and call it every day from n8n, Make or Zapier to get the customers to email.

#### Can AI show the orders in Manual Revision for a GotPhoto job and release those with no crop issues?

Yes. GotPhoto holds orders in Manual Revision in the job so you can check crops. With Cotlet, your agent lists those orders in your signed-in account, checks each for crop issues and releases the clean ones. Nothing is released until you say yes.

Ask your agent: "Show the GotPhoto orders in Manual Revision for this job and list which have no crop issues. Release them after my OK."

As an API endpoint: Yes. Save the Manual Revision list as an endpoint in Cotlet and call it each morning from n8n, Make or Zapier during selling.

#### Can AI enter paper orders from proof cards as manual orders in GotPhoto and show me the totals first?

Yes. GotPhoto has Order Entry for manual orders. With Cotlet, your agent reads the proof cards you give it, prepares each order in your signed-in account and shows the totals. Nothing is saved until you say yes.

Ask your agent: "Read these proof cards and prepare each as a manual order in GotPhoto Order Entry. Show me the totals before saving anything."

#### Can AI list the self-fulfilled products I must produce this week in GotPhoto with sizes and shipping groups?

Yes. GotPhoto has a Production tab for self-fulfilled products. With Cotlet, your agent reads it in your signed-in account and gives you one list of what to produce this week with sizes and shipping groups. It only reads.

Ask your agent: "List the self-fulfilled products I must produce this week in GotPhoto, with sizes, quantities and shipping groups."

As an API endpoint: Yes. Save the production list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it by email.

### Names lists and student data

#### Can AI check the GotPhoto student data export for red and yellow flags and list the students to fix?

Yes. GotPhoto's Student Data Export preview marks missing student data with red flags and missing photos with yellow flags. With Cotlet, your agent opens the preview in your signed-in account and lists each flagged student with what is missing. It only reads.

Ask your agent: "Check the GotPhoto student data export for this job, list every student with a red or yellow flag and say what is missing."

As an API endpoint: Yes. Save the flag check as an endpoint in Cotlet and call it from n8n, Make or a script before you send the export to a school.

#### Can AI check the names list for my next GotPhoto job for duplicates, missing emails and students without a photo?

Yes. With Cotlet, your agent reads the names list of the job in your signed-in GotPhoto account and lists duplicate students, rows with no email and students with no photo. It only reads.

Ask your agent: "Check the names list for my next GotPhoto job and list duplicates, missing emails and students without a photo."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to get the problems by email.

### Jobs, reports and backups

#### Can AI put this season's GotPhoto jobs in a sheet with orders, revenue, conversion and fees?

Yes. With Cotlet, your agent reads your jobs and orders in your signed-in GotPhoto account and adds one row per job to your Google Sheet with orders, revenue, conversion and fees. It is a copy you keep. Nothing is added until you say yes.

Ask your agent: "Add one row per GotPhoto job from this season to my Google Sheet with orders, revenue, conversion and fees."

As an API endpoint: Yes. Save the season read as an endpoint in Cotlet that returns JSON per job, and call it monthly from n8n, Make or Zapier to update the sheet.

#### Can AI archive all completed GotPhoto jobs older than 90 days after listing them for me to confirm?

Yes. GotPhoto has a bulk archive for jobs. With Cotlet, your agent lists the completed jobs older than 90 days in your signed-in account and archives them in one go. Nothing is archived until you say yes.

Ask your agent: "List GotPhoto jobs that are completed and older than 90 days. After my OK, archive them all."

As an API endpoint: Yes. Save the old-job list as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier to get the review list.

#### Can AI download the originals of a GotPhoto job and album to my computer?

Yes. GotPhoto's Photo Management has Download original photos for a whole job and Download album for one album. With Cotlet, your agent starts the download in your signed-in account for the job or album you name.

Ask your agent: "Download the original photos of the Lincoln Elementary fall job from GotPhoto Photo Management, and the album named Grade 3."

#### Can AI keep my GotPhoto account tidy so I spend less time on admin?

Yes. With Cotlet, your agent goes through your signed-in GotPhoto account each week and reports the open carts, expired download links, orders waiting in Manual Revision and old jobs to archive, in one short list. It only reads, and you decide what to change.

Ask your agent: "Check my GotPhoto account and give me one list: open carts per job, expired download links, orders in Manual Revision and completed jobs older than 90 days."

As an API endpoint: Yes. Save the weekly check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get the list by email.

## Questions from GotPhoto users

**Does GotPhoto have an API?**

GotPhoto documents an Admin API v4, and access is available exclusively to recognized Lab partners and Enterprise customers on a custom plan (checked 28 Nov 2026). With Cotlet.dev you build your own GotPhoto API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/gotphoto

**How do I connect GotPhoto to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to GotPhoto once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no GotPhoto API key.

**Is there a way to use Claude with GotPhoto?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own GotPhoto account.

**Is there a GotPhoto MCP server?**

GotPhoto has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own GotPhoto account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does GotPhoto have an API or MCP server I can use for my business?**

GotPhoto has no official MCP server. Its Admin API v4 is for recognized Lab partners and Enterprise customers (checked 28 Nov 2026). Cotlet.dev works in your GotPhoto account in a browser, with no key.

**Can ChatGPT or Claude renew expired GotPhoto download links?**

Yes, with your approval. The agent lists the digital orders with an expired link, renews them and tells you which customers to contact.

## Find it on

- [GotPhoto on Cotlet.dev](https://cotlet.dev/integrations/mcp/gotphoto?utm_source=github&utm_medium=readme&utm_campaign=gotphoto&utm_content=find)
- [PyPI package gotphoto-mcp](https://pypi.org/project/gotphoto-mcp/)
- [Odel](https://odel.app/modules/cotlet/gotphoto)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/gotphoto/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/gotphoto?utm_source=github&utm_medium=readme&utm_campaign=gotphoto

Start free: https://cotlet.dev/signup?app=gotphoto&utm_source=github&utm_medium=readme&utm_campaign=gotphoto
