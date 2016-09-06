## JS

	var queryParams = {
		$from: 'modelos_insumos',
		$using: 'id_modelo_insumo',
		$fields: ['id_modelo_insumo', 'codigo', 'nome', 'referencia', 'fracionamento', {
			$inner: 'categorias_insumos',
			$using: 'id_categoria_insumo',
			$fields: [{
				$field: 'nome',
				$as: 'categoria'
			}, {
				$inner: 'categorias_insumos_departamentos',
				$using: 'id_categoria_insumo_departamento',
				$fields: [{
					$field: 'nome',
					$as: 'departamento'
				},]
			}]
		}, {
			$inner: 'categorias_unidades_medidas',
			$using: 'id_categoria_unidade_medida',
			$fields: [{
				$field: 'sigla',
				$as: 'unidade'
			},]
		}],
		$where: []
	};


	if (departamentosArray) {
		queryParams.$where.push({
			$table: "categorias_insumos_departamentos",
			$field: "id_categoria_insumo_departamento",
			$in: departamentosArray
		});
	}


	if (searchOptions.keywords) {
		queryParams.$where.push({
			$or: [{
				$field: "nome",
				$like: "%" + searchOptions.keywords + "%"
			}, {
				$field: "codigo",
				$like: "%" + searchOptions.keywords + "%"
			}, {
				$field: "referencia",
				$like: "%" + searchOptions.keywords + "%"
			}]
		});
	}


## SQL

Using this variables: 

> departamentosArray = ['15', '16', '19']

> searchOptions.keywords = 'dip'

	SELECT `modelos_insumos`.`id_modelo_insumo`,
	`modelos_insumos`.`codigo`,
	`modelos_insumos`.`nome`,
	`modelos_insumos`.`referencia`,
	`modelos_insumos`.`fracionamento`,
	`categorias_insumos`.`nome` AS categoria,
	`categorias_insumos_departamentos`.`nome` AS departamento,
	`categorias_unidades_medidas`.`sigla` AS unidade 
	FROM `modelos_insumos`
	INNER JOIN `categorias_insumos` USING(`id_categoria_insumo`) 
	INNER JOIN `categorias_insumos_departamentos` USING(`id_categoria_insumo_departamento`) 
	INNER JOIN `categorias_unidades_medidas` USING(`id_categoria_unidade_medida`) 
	WHERE `categorias_insumos_departamentos`.`id_categoria_insumo_departamento` IN ('15','16','19') 
	AND (`modelos_insumos`.`nome` LIKE '%dip%' OR `modelos_insumos`.`codigo` LIKE '%dip%' OR `modelos_insumos`.`referencia` LIKE '%dip%')
