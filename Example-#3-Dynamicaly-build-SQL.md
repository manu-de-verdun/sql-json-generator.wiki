	var queryParams = {
		$from: 'chamados_logs',
		$fields: ['id_chamado_log', 'id_chamado', 'id_categoria_responsavel_chamado' , 'id_setor_responsavel' , 'timestamp' , 'log' ],
		$where: []
	};
	
	queryParams.$where.push({
		$field: "id_chamado",
		$eq :searchOptions.id_chamado
	});

	// Add setor - unidade - entidade when lookinf for a chamado id
	queryParams.$fields.push ( {
		$inner: 'setores',
		$on: {
			$parent: 'id_setor_responsavel',
			$child: 'id_setor'
		},
		$fields: ['id_setor', {
			$field: 'nome',
			$as: 'setor'
		}, {
			$inner: 'unidades',
			$using: 'id_unidade',
			$fields: ['id_unidade', {
				$field: 'nome',
				$as: 'unidade'
			}, {
				$inner: 'entidades',
				$using: 'id_entidade',
				$fields: ['id_entidade', {
					$field: 'sigla',
					$as: 'entidade'
				}]
			}]
		}]
	});

	queryParams.$fields.push ({
		$inner: 'categorias_responsaveis_chamados',
		$on : [{
			$parent : 'id_categoria_responsavel_chamado',
			$child: 'id_categoria_responsavel_chamado'
		},{
			$parent : 'id_setor_responsavel',
			$child: 'id_setor_responsavel'
		}],
		$fields: [{
			$field: 'nome',
			$as: 'crc'
		},{
			$field: 'nome_small',
			$as: 'crc_sigla'
		}]
	});
	
	var  innerUsuario =   {
        $inner : 'usuarios',
        $using : 'id_usuario',
        $fields : [
            'id_usuario',
            {
                $field: 'nome',
                $as: 'usuario'
            },
            'sobrenome',
            'login'
        ]
    };

	
    queryParams.$fields.push(innerUsuario);


Result:

	SELECT `chamados_logs`.`id_chamado_log`, `chamados_logs`.`id_chamado`, `chamados_logs`.`id_categoria_responsavel_chamado`, `chamados_logs`.`id_setor_responsavel`, `chamados_logs`.`timestamp`, `chamados_logs`.`log`, `setores`.`id_setor`, `setores`.`nome` AS setor, `unidades`.`id_unidade`, `unidades`.`nome` AS unidade, `entidades`.`id_entidade`, `entidades`.`sigla` AS entidade, `categorias_responsaveis_chamados`.`nome` AS crc, `categorias_responsaveis_chamados`.`nome_small` AS crc_sigla, `usuarios`.`id_usuario`, `usuarios`.`nome` AS usuario, `usuarios`.`sobrenome`, `usuarios`.`login` 
	FROM `chamados_logs` 
	INNER JOIN `setores` ON `chamados_logs`.`id_setor_responsavel` = `setores`.`id_setor` 
	INNER JOIN `unidades` USING(`id_unidade`) 
	INNER JOIN `entidades` USING(`id_entidade`) 
	INNER JOIN `categorias_responsaveis_chamados` ON (`chamados_logs`.`id_categoria_responsavel_chamado` = `categorias_responsaveis_chamados`.`id_categoria_responsavel_chamado` AND `chamados_logs`.`id_setor_responsavel` = `categorias_responsaveis_chamados`.`id_setor_responsavel` ) 
	INNER JOIN `usuarios` USING(`id_usuario`) 
	WHERE `chamados_logs`.`id_chamado` = '33832' 
	ORDER BY `chamados_logs`.`timestamp` DESC
