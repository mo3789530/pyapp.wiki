スキーマ
```
{
    "FastapiApp": {
        "commonTypes": {
            "PersonType": {
                "type": "Record",
                "attributes": {
                    "email": {
                        "type": "String"
                    }
                }
            },
            "ContextType": {
                "type": "Record",
                "attributes": {
                    "authenticated": {
                        "type": "Boolean",
                        "required": true
                    },
                    "path": {
                        "type": "String"
                    },
                    "pathTenantMacher": {
                        "type": "Boolean"
                    }
                }
            }
        },
        "entityTypes": {
            "User": {
                "shape": {
                    "type": "Record",
                    "attributes": {
                        "Role": {
                            "type": "String"
                        }
                    }
                },
                "memberOfTypes": [
                    "Role"
                ]
            },
            "Application": {
                "shape": {
                    "type": "Record",
                    "attributes": {}
                },
                "memberOfTypes": []
            },
            "Role": {
                "shape": {
                    "type": "Record",
                    "attributes": {}
                }
            },
            "Tenant": {
                "shape": {
                    "type": "Record",
                    "attributes": {}
                }
            }
        },
        "actions": {
            "GET": {
                "appliesTo": {
                    "principalTypes": [
                        "User"
                    ],
                    "resourceTypes": [
                        "Application"
                    ],
                    "context": {
                        "type": "ContextType"
                    }
                }
            },
            "POST": {
                "appliesTo": {
                    "principalTypes": [
                        "User"
                    ],
                    "resourceTypes": [
                        "Application"
                    ],
                    "context": {
                        "type": "ContextType"
                    }
                }
            }
        }
    }
}
```

ポリシー
```

permit (
  principal,
  action in FastapiApp::Action::"GET",
  resource
)when {
  principal["Role"] == "other" &&
  context.authenticated == true
};



permit (
  principal,
  action,
  resource
)when {
  principal["Role"] == "admin" &&
  context.authenticated == true &&
  context.pathTenantMacher == true
};

```


```
[
    {
        "uid": {
            "type": "FastapiApp::User",
            "id": "user123"
        },
        "attrs": {
            "Role": "other"
        },
        "parents": [
            {
                "type": "FastapiApp::Role",
                "id": "admin"
            }
        ]
    },
    {
        "uid": {
            "type": "FastapiApp::Application",
            "id": "test"
        },
        "attrs": {},
        "parents": []
    },
    {
        "uid": {
            "type": "FastapiApp::Tenant",
            "id": "tenantA"
        },
        "attrs": {},
        "parents": []
    },
    {
        "uid": {
            "type": "FastapiApp::Tenant",
            "id": "tenantB"
        },
        "attrs": {},
        "parents": []
    },
    {
        "uid": {
            "type": "FastapiApp::Role",
            "id": "admin"
        },
        "attrs": {},
        "parents": []
    }
]
```