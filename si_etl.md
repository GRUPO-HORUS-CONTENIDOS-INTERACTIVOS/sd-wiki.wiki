# Siembra Inteligente: ETL

Trabajo realizado sobre el ticket [SD-7304](https://softwarenatura.atlassian.net/browse/SD-7304).

## Diagramas

- Documentación de la arquitectura propuesta para lograr el reporte de Desempeño:
[High-level architecture DS in AWS | Lucidchart](https://lucid.app/lucidchart/invitations/accept/inv_e20598a9-18db-4fb1-ad51-bea9a33ea1a7)
- Pasos en el proceso de ETL [Siembra Inteligente Data Science](https://miro.com/app/board/o9J_l3huTWY=/)


## Recursos creados en AWS

Tienen el tag `Project: SiembraInteligente`. Se pueden revisar en el siguiente [link](https://console.aws.amazon.com/resource-groups/tag-editor/find-resources?region=us-east-1#query=regions:!%28us-east-1%29,resourceTypes:!%28%27AWS::AllSupported%27%29,tagFilters:!%28%28key:Project,values:!%28SiembraInteligente%29%29%29,type:TAG_EDITOR_1_0).

### S3
- Los datos fuente se almacenan en el bucket de S3 `sd-glue-storage`.

### AWS Glue
- No soporta MySQL 8, se usa S3 para los datos de entrada y salida.


### AWS Redshift
- Se usa la versión free tier (no se pudo configurar VPC, ni configurar Glue como data source)


# Referencia

https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html