# Sistema de cinto

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de cinto!**


### wortex_cinto

```lua

-- Apenas server-side

exports['wortex_cinto']:getBell( player ) -- verificar se estar com cinto ou nao (true para sim, false para nao) [Boolean value]
exports['wortex_cinto']:setBell( player, state ) -- setar/remover cinto de um player.

-- Exemplo de uso:

addCommandHandler('cinto', function (player)
    local bell = exports['wortex_cinto']:getBell( player )
    exports['wortex_cinto']:setBell( player, not bell )
end)
```

