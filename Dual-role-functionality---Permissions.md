# !!! PAGE IN DEVELOPMENT !!!!
***
## Page in development. Please visit later
  
  
[Permissions to Endpoints](https://docs.google.com/spreadsheets/d/1Tqlhmmh2ePDF4Qase6Or_i57TERYmjyZ/edit?usp=sharing&ouid=104627373327911387154&rtpof=true&sd=true)

[Perms for CRUD in ViewSets.pdf](https://github.com/Project-Stage-Academy/UA-1155-bravo/files/15188544/Perms.for.CRUD.in.ViewSets.pdf)

  
***  
# TEXT BELOW IS IN DRAFT, NOT READY FOR USE. DO NOT RELY ON IT.  
  
## Available permissions are listed below. A ViewSet / view will return error 403 unless:  
* `IsInvestorRole` - the client (from whom an HTTP has been made) has selected a role of Investor (but no InvestCo is selected by the client in the current session)  
* `IsStartupRole` - the client has selected a role of Startup (but no StartupCo has been selected by him)  
* `IsInvestorCompanySelected` - the client acts in the current session as an Investor AND has selected an InvestCo   
* `IsStartupCompanySelected` - the client acts in the current session as a Startup AND has selected an StartupCo   
  
***  
## Usage for Viewsets / views you have _designed for a single endpoint_ (custom views)
1. In your `views.py`, from `users.permissions` import each of the above permission classes that you intend to use.  
2. In the viewset, define permission_classes, for example `permission_classes = [IsInvestorRole]` or `permission_classes = [IsInvestorRole | IsStartupCompanySelected]`. Note the importance of using _bitwise OR_ operator (`|`) rather than coma (`,`). The former will apply logical OR to the list of permissions, whilst the latter - logical AND.  
  
## Usage for ViewSets that _allow several request methods at the same endpoint_ (ModelViewSet)  

**TO BE COMLETED**  
  
### Option 1 example  
    `def get_permissions(self):  
        if self.action == 'retrieve':  
            permission_classes = [IsInvestorRole | IsStartupCompanySelected]  
        elif self.action == 'create':  
            permission_classes = [IsStartupRole]  
        elif self.action == 'update' or self.action == 'partial_update' or self.action == 'destroy':  
            permission_classes = [IsStartupCompanySelected]  
        else:  
            permission_classes = [IsAuthenticated]  
        return [permission() for permission in permission_classes]`  
  
### Option 2 example  
     `from rest_framework import permissions  
       
      from users.decorators import user_role_permissions  
       
     permissions_map = {  
       ('GET', 'list'): [IsInvestorRole],  
       ('GET', 'retrieve'): [IsInvestorCompanySelected, IsStartupCompanySelected],  
       ('POST', 'create'): [IsStartupRole],  
       ('PUT', 'update'): [IsStartupCompanySelected],  
       ('DELETE', 'destroy'): [IsStartupCompanySelected],  
       ('DELETE', 'delete_all'): [permissions.IsAdminUser],  
     }  
   
     @user_role_permissions(permissions_map)  
     class ProjectViewSet(viewsets.ModelViewSet):  
         [rest of the code]`  
  
  
Option 2 requires file decoators.py in app "users" which is yet to be provided. Draft code for the decorator file (is not tested as yet):  
    `from rest_framework import permissions  
     from rest_framework.exceptions import PermissionDenied  
       
    def user_role_permissions(permissions_map):  
    def decorator(viewset):  
        original_get_permissions = viewset.get_permissions  
             
        def get_permissions(self):  
            # Determine which permissions to use based on the request method  
            method = self.request.method  
            if method in permissions_map:  
                method_permissions = permissions_map[method]  
            
                # Apply "OR" logic for permissions  
                for permission in method_permissions:  
                    if permission().has_permission(self.request, self):  
                        return [permission()]  
                raise PermissionDenied("You do not have permission to perform this action.")  
                      
            # Fallback to the original permissions if method is not defined in permissions_map  
            return original_get_permissions(self)  
            
        viewset.get_permissions = get_permissions  
        return viewset  
            
     return decorator`  
  
***  
