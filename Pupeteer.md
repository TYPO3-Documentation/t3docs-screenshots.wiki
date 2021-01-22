https://try-puppeteer.appspot.com/ 
https://www.startpage.com/do/dsearch?query=youtube+puppeteer
Good: https://www.youtube.com/watch?v=MbnATLCuKI4 (bearbeitet) 
20:38 Uhr
https://pptr.dev/

`{`
    `"url": "http://t3-master.vm/typo3/",`
    `"routes": [`
        `{`
            `"name": "pagemodule",`
            `"path": "index.php?route=%2Fmodule%2Fweb%2Flayout&id=5",`
            `"click": "#element-tt_content-6 .btn-group-sm a",`
            `"selector": ".typo3-TCEforms"`
        `},`
        `{`
            `"name": "multiple pages",`
            `"path": "index.php?route=%2Fpages%2Fnew&id=5",`
            `"click": "",`
            `"selector": ".module-body"`
        `}`
    `]`
`}`

`const puppeteer = require('puppeteer');`
`(async () => {`
  `const browser = await puppeteer.launch();`
  `const page = await browser.newPage();`
  `await page.goto('https://example.com');`
  `await page.screenshot({path: 'example.png'});`
  `await browser.close();`
`})();`