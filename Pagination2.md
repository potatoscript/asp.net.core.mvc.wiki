- index.html
```cshtml
 <table cellpadding="0" cellspacing="0">
            <tr>
                @if (ViewBag.first > 10)
                {
                    <td style="padding-left:5px;">
                        <button class="next" onclick="PageClick(@ViewBag.first-10,@ViewBag.first-10,@ViewBag.last-10);">&#60&#60</button>
                    </td>
                }
                @for (int i = 1; i <= ViewBag.PageCount; i++)
                {
                    if (i >= ViewBag.first && i <= ViewBag.last)
                    {
                        <td style="padding-left:5px;">
                            @if (i != ViewBag.CurrentPageIndex)
                            {
                                <button onclick="PageClick(@i,@ViewBag.first,@ViewBag.last);">@i</button>
                            }
                            else
                            {
                                <input type="text" class="currentPage" value="@i" />
                            }
                        </td>
                    }

                }
                @if (ViewBag.PageCount >= ViewBag.first+10)
                {
                    <td  style="padding-left:5px;">
                        <button class="next" onclick="PageClick(@ViewBag.first+10,@ViewBag.first+10,@ViewBag.last+10);">&#62&#62</button>
                    </td>
                }
            </tr>
        </table>
        <input type="hidden" id="hfCurrentPageIndex" name="currentPageIndex" />
```
- site.js
```javascript
function PageClick(page, first, last) {
    var url = _url + "Home/IndexPage?CurrentPage="+page+"&&first="+first+"&&last="+last;
    window.location.href = url;
}
```
- HomeController.cs
```cs
public async Task<IActionResult> IndexPage(int CurrentPage, int first, int last)
        {

            Cost list = new Cost();
            List<Cost> cost_ = new List<Cost>();

            HttpClient clientdata = _api.Initial();

            var action = "api/cost/get-cost-by-page/" + CurrentPage;

            HttpResponseMessage resdata = await clientdata.GetAsync(action);

            resdata.EnsureSuccessStatusCode();

            ViewBag.PageCount = 1;
            ViewBag.CurrentPageIndex = 1;

            ViewBag.first = first;
            ViewBag.last = last;


            if (resdata.IsSuccessStatusCode)
            {
                var resultdata = resdata.Content.ReadAsStringAsync().Result;
                cost_ = JsonConvert.DeserializeObject<List<Cost>>(resultdata);

                ViewBag.PageCount = cost_[0].PageCount;
                ViewBag.CurrentPageIndex = cost_[0].CurrentPageIndex;

                foreach (var o in cost_)
                {
                    list.data.Add(new Cost
                    {
                        doc_no = o.doc_no,
                        wr_no = o.wr_no,
                        sales = o.sales,
                        parts_code = o.parts_code,
                        product = o.product,
                        issue_date = o.issue_date,
                        expired_by = o.expired_by,
                        approved_by = o.approved_by,
                        CostId = o.CostId

                    });
                }

            }
            List<Cost> model = list.data.ToList();
            ViewData["data"] = model;

            return View("Index");
        }
```