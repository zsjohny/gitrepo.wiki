Now, we maintain all users under Django Admin using its own permission and authentication functionalities.
Only Super User can manager User permissions and authentication.

|Name|Chinese Role Name|Sample|
|-------|-------|-------|
|Super User|超级用户|zhenya|

## Each User has below fields in Django Admin
* **Active** : Designates whether a user should be treated as active. Unselect this instead of deleting accounts
* **Staff** : Designates whether a user can log into Django Admin
* **Super User** : Designates a user has all permissions without explicitly assigning them.
* **Group** : May assign group(s) to a User


### Application User 系统应用用户

##### 1. Website User 网站用户

User has only **Active** field checked. 

通过 https://www.ylly.com/accounts/login/ 来登录

##### 2. Agent Booking Engine 代理预定系统用户

|Group Name|Chinese Role Name|Description|Sample|
|-------|-------|-------|-------|
|Supplier|供应商| The one that supplies goods to YLLY, for example packages. | warren.xu2 |
|Agent|代理商|The one that purchases products from YLLY, for example cruises and packages, resell to his end-users | free.xu |
|Affiliate Specialist|同业管理员| manage all Affiliate in Django Admin | catherine |


##### 3. Internal User 内部用户

|Group Name|Chinese Role Name|Description|Sample|
|-------|-------|-------|-------|
|OP|操作|the one who following up all bookings | sara |
|Operation Manager|操作主管| manager of all Operators | catherine |
|Translator|翻译| translator english contents | emma.wu |
|Translation Manager|翻译主管| manager of all translators | jenny |
|Content Manager|内容编辑| manager of all contents | alice.he |
|Api Manager|API管理员|control API access for partners| mark |

通过 ylly.com/admin 来登录。

### Django User - Django用户

|Group Name|Chinese Role Name|Description|Sample|
|-------|-------|-------|-------|
|Developer|程序员| software developers under one group, it has some common permissions| matt |
|QA|测试| Quality assurance engineers under one group, it has some common permissions| nikki |
|Product Manager|产品经理| PMs under one group, it has some common permissions | Feng |
| Employee |员工| staff, employee of YLLY| matt |
| Mobile |手机开发工程师| for API/APP access in django admin |chris|

