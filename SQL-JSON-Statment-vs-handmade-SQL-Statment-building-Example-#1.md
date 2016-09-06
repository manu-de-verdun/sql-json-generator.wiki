# SQL-JSON vs handmade


## SQL

    SELECT `mi_itens_inventarios`.`id_mi_item_inventario`,
    `mi_itens_inventarios`.`folha`,
    `mi_itens_inventarios`.`lote`,
    DATE_FORMAT(`mi_itens_inventarios`.`validade`,'%Y-%m-%d') AS validade,
    `mi_itens_inventarios`.`quantidade`,
    `mi_itens_inventarios`.`id_usuario`,
    `mi_itens_inventarios`.`timestamp`,
    `mi_itens_inventarios`.`deleted`,
    `usuarios`.`nome` AS usuario,
    `modelos_insumos`.`codigo`,
    `modelos_insumos`.`nome`,
    `modelos_insumos`.`referencia`,
    `modelos_insumos`.`lote`,
    `modelos_insumos`.`fracionamento`,
    `categorias_insumos`.`nome` AS categoria,
    `categorias_insumos_departamentos`.`nome` AS departamento,
    `categorias_unidades_medidas`.`sigla` AS unidade
    FROM `mi_itens_inventarios`
    INNER JOIN `usuarios` USING(`id_usuario`)
    INNER JOIN `modelos_insumos` USING(`id_modelo_insumo`)
    INNER JOIN `categorias_insumos` USING(`id_categoria_insumo`)
    INNER JOIN `categorias_insumos_departamentos` USING(`id_categoria_insumo_departamento`)
    INNER JOIN `categorias_unidades_medidas` USING(`id_categoria_unidade_medida`)
    WHERE `mi_itens_inventarios`.`arquivado` = '0' 

## SQL_JSON

    var joinUsuario = {
         $inner: 'usuarios',
         $using: 'id_usuario',
         $fields: [
             { $field: 'nome', $as: 'usuario'}
         ]
     };

     var joinModeloInsumo  = {
         $inner: 'modelos_insumos',
         $using: 'id_modelo_insumo',
         $fields: [
             'codigo',
             'nome',
             'referencia',
             'lote',
             'fracionamento',
             {
                 $inner: 'categorias_insumos',
                 $using: 'id_categoria_insumo',
                 $fields: [
                     { $field : 'nome', $as: 'categoria'},
                     {
                         $inner: 'categorias_insumos_departamentos',
                         $using: 'id_categoria_insumo_departamento',
                         $fields: [
                             { $field : 'nome', $as: 'departamento'},
                         ]
                     }
                 ]
             },
             {
                 $inner: 'categorias_unidades_medidas',
                 $using: 'id_categoria_unidade_medida',
                 $fields: [
                      { $field : 'sigla', $as: 'unidade'},
                 ]
             }
         ]
     };

     var queryParams = {
         $from : 'mi_itens_inventarios',
         $fields: [
             'id_mi_item_inventario',
             'folha',
             'lote',
             { $field: 'validade', $dateFormat: '%Y-%m-%d', $as:  'validade'  },
             'quantidade',
             'id_usuario',
             'timestamp',
             'deleted',
             joinUsuario,
             joinModeloInsumo
         ],
         $where : [{
             arquivado : 0
         }]
     };

### JS

     var sql = "SELECT " +
         "categorias_insumos_departamentos.id_categoria_insumo_departamento, " +
         "categorias_insumos_departamentos.nome as departamento, " +
         "categorias_insumos.id_categoria_insumo, " +
         "categorias_insumos.nome as categoria, " +
         "categorias_unidades_medidas.id_categoria_unidade_medida, " +
         "categorias_unidades_medidas.sigla as unidade, " +
         "modelos_insumos.id_modelo_insumo, " +
         "modelos_insumos.codigo, " +
         "modelos_insumos.nome," +
         "modelos_insumos.referencia," +
         "modelos_insumos.lote," +
         "modelos_insumos.fracionamento," +
         "modelos_insumos.ativo, " +
         "mi_itens_inventarios.id_mi_item_inventario, " +
         "mi_itens_inventarios.folha, " +
         "mi_itens_inventarios.lote, " +
         "DATE_FORMAT(mi_itens_inventarios.validade,'%Y-%m-%d') as validade, " +
         "mi_itens_inventarios.quantidade, " +
         "mi_itens_inventarios.id_usuario, " +
         "mi_itens_inventarios.timestamp, " +
         "mi_itens_inventarios.deleted, " +
         "usuarios.nome as usuario " +
         "FROM mi_itens_inventarios " +
         "INNER JOIN modelos_insumos USING(id_modelo_insumo) " +
         "INNER JOIN categorias_insumos USING(id_categoria_insumo) " +
         "INNER JOIN categorias_insumos_departamentos USING(id_categoria_insumo_departamento) " +
         "INNER JOIN usuarios USING(id_usuario) " +
         "INNER JOIN categorias_unidades_medidas USING(id_categoria_unidade_medida) ";
