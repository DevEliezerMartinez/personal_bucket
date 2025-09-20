# Asistente digital de Whatsapp
**Descripción**


API backend en Python que automatiza el envío de mensajes de WhatsApp a partir de datos de formularios. Integra WhatsApp Business API oficial para envío de confirmaciones y notificaciones automáticas, gestionando webhooks para el seguimiento de estados de mensajes.

**Características**

- API REST para procesamiento de formularios
- Integración con WhatsApp Business API oficial
- Gestión de webhooks y eventos de mensajes
- Sistema de plantillas personalizables
- Envío automatizado de confirmaciones

![Screenshot.](./Diagrama.png)


# Token de acceso
EAAS21EO3ZCN0BPeA4GnBeXFWri8eksZAWtMOIWxrL5hP7BUsGh8ZBEEviVhZCwNvhaDlIpmDBVKFpFhmxFm4UgFPmUVA7GQUgCHwSQuvZCZBQ8MRwP6hMYgMCDvM0NiAQTOayickv0bKBYaUWVx5n52gz1GatKwclSWh6WhIIEk8ZCcmfRr6mtKdjWqZAmkXiSaThYaaiy89PK2jtxJ0kz2Vm93cazGRbxv1ZBY0shLRLLElJoFoZD


curl -i -X POST https://graph.facebook.com/v22.0/823866010801697/messages -H 'Authorization: Bearer EAAS21EO3ZCN0BPeA4GnBeXFWri8eksZAWtMOIWxrL5hP7BUsGh8ZBEEviVhZCwNvhaDlIpmDBVKFpFhmxFm4UgFPmUVA7GQUgCHwSQuvZCZBQ8MRwP6hMYgMCDvM0NiAQTOayickv0bKBYaUWVx5n52gz1GatKwclSWh6WhIIEk8ZCcmfRr6mtKdjWqZAmkXiSaThYaaiy89PK2jtxJ0kz2Vm93cazGRbxv1ZBY0shLRLLElJoFoZD' -H 'Content-Type: application/json' -d '{ "messaging_product": "whatsapp", "to": "527331701927", "type": "template", "template": { "name": "hello_world", "language": { "code": "en_US" } } }'
