## How to use the Powershell script with a FastVue YouTube Activity Report

1. If you haven't already done so, you need to create a YouTube Activity Report in FastVue reporter and run it. 
![Create the FastVue Activity report](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=aQppMW%2bJx4f9fj2bbOoSdZ9uqHBp%2boERXrEw3ZbjTQc%3d&docid=030b5d81a619940a1b53db8d216cb6eb5&rev=1)

2. Once run, export the result of the Activity report to a csv file.
![Export the result to csv](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=JhG3DG%2fLUUiKGOfVyl6Gt8TUqaIj%2bTb4U26v3FsyE0M%3d&docid=04ef8f4e91a66465881d7b34c74faeb8d&rev=1)

3. Run the script in Powershell; you don't need to specify the FastVue csv file in the command (although you can) and the -unique parameter is optional.
![Run in Powershell](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=IM1SEOkT3W7NNvhbcE75jEleJ7%2bXHXw7oSdYCNYXQDg%3d&docid=03d9e28793ce146239bc1c9f1bc85b24c&rev=1)

4. If you don't specify a csv file you will be prompted to select one.
![Select a FastVue Activity csv file](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=czOUGYftqmKeSsgtogGYORp0%2fiPRyHHR3KqAbL5feqk%3d&docid=0a3dfc04b401a44ae9452b89cb05fe7c6&rev=1)

5. Once selected, the script will extract the YouTube URL and user information and display the results in a Grid View. You can then filter the results and select the entries you want to get the titles for.
![Filter and select entries](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=CUpunwUc2B8mf3fmAuD2uVSIbNykUK5PfAt4AvOfRC8%3d&docid=0489390def68b4226bb6e8ee9bc610ebc&rev=1)

6. The script will then pull the details for each video from the YouTube page.
![Get titles form YouTube](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=FerOF99ArxaFxROnasA9ZS0Bp6FyOQGa7U8d04i88Ag%3d&docid=03ddf86f55bbd46b39c721ab30fb13be1&rev=1)

7. The results, including the Title, will be displayed in a Grid View. Select the results you want to save as a csv file and hit OK.
![Select entries to save to csv](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=SD6eKVhGNjMC2UBKh1hsuh9NlXszbj0gZHbpZctfo5o%3d&docid=0781acd13da784a3bbfd50e2aef62abb8&rev=1)

8. You will be prompted to save the file.
![Prompt to save](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=5RqUucbRG9W4XE6uIx1uPL11Uv5SraKr2zJOwxsXulc%3d&docid=0b004e699732c4c20b2c09c41beccc057&rev=1)

9. If you do, you can browse and save the file.
![Browse to save](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=jTnrd1kIGzwlYSaz97UD%2bkyhANn%2fxxNu8ayUDdiEJAY%3d&docid=0c034ee265cf84a008a68906bdec13e88&rev=1)

10. If you open the csv file in Microsoft Excel you can create a new column and use the HYPERLINK formula to create clickable links - this is very useful. Save the file as an Excel Workbook rather than a csv file.
![Open in Excel and use hyperlink formula](https://queenelizabethcumbriasch-my.sharepoint.com/personal/jim_queenelizabeth_cumbria_sch_uk/_layouts/15/guestaccess.aspx?guestaccesstoken=uD4%2fxAqqvcrasbZ6v6gq1lbtFLbCi2AZUxyK34ymc2s%3d&docid=0b307b9dd32eb447c9ed625ec22615bea&rev=1)

