reference: https://github.com/KefRisen/gitlab_ad_sync/blob/master/adsync.py

```
#!/usr/bin/python2
#-*- coding: UTF-8 -*-
import sys
import argparse
import requests
import ldap
import json

reload(sys)
sys.setdefaultencoding('utf-8')

ldap_uri = 'ldap://ad.xxx.com.cn:389'
ldap_user_base = 'BASE_DN'
ldap_filter = 'LDAP_SEARCH_FILTER'
ldap_user = 'LDAP_BIND_USER'
ldap_pass = 'LDAP_BIND_PASSWORD'
gitlab_private_token = '***************'
gitlab_server_url = 'http://gitlab.xxx.com'


# Parse username(s) from command line
parser = argparse.ArgumentParser()
parser.add_argument('users', nargs='+')
args = parser.parse_args()


# Bind to LDAP
l = ldap.initialize(ldap_uri)
l.simple_bind_s(ldap_user, ldap_pass)

header = {'PRIVATE-TOKEN':gitlab_private_token}
i=1
for input_user in args.users:
    api_request = requests.get(gitlab_server_url+"/api/v3/users?per_page=200&page=%s&username=%s"%(i,input_user), headers=header)
    gl_users = json.loads(api_request.text)
    if gl_users:
        for gl_user in gl_users:
            if gl_user['state'] == 'active':
                search_result = l.search_s(ldap_user_base, ldap.SCOPE_SUBTREE, ldap_filter % gl_user['username'], [])
                gl_userLdapDN = "NONE_IN_RD"
                if search_result:
                    gl_userLdapDN,_ = search_result[0]

                for identity in gl_user['identities']:
                    if gl_userLdapDN != identity['extern_uid']:
                        print ' --> '.join((gl_user['name'],gl_user['username'],identity['provider'],identity['extern_uid'],gl_userLdapDN))
                        modify_user_info = {
                            #'username' : gl_user['username'],
                            #'name' : gl_user['name'],
                            #'skype' : gl_user['skype'],
                            #'linkedin' : gl_user['linkedin'],
                            #'twitter' : gl_user['twitter'],
                            #'website_url' : gl_user['website_url'],
                            #'projects_limit' : gl_user['projects_limit'],
                            #'bio' : gl_user['bio'],
                            'provider': 'ldapmain',
                            'extern_uid': gl_userLdapDN
                        }
                        modify_api_request = requests.put(gitlab_server_url+"/api/v3/users/%s"%gl_user['id'],data=modify_user_info, headers=header)
                        print modify_api_request
                        print modify_api_request.text
```